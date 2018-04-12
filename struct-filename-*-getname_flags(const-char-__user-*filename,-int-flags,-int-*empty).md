## Code
```c
/* fs/namei.c */
 126 struct filename *
 127 getname_flags(const char __user *filename, int flags, int *empty)
 128 {
 129         struct filename *result;
 130         char *kname;
 131         int len;
 132
 133         result = audit_reusename(filename);
 134         if (result)
 135                 return result;
 136
 137         result = __getname();
 138         if (unlikely(!result))
 139                 return ERR_PTR(-ENOMEM);
 140
 141         /*
 142          * First, try to embed the struct filename inside the names_cache
 143          * allocation
 144          */
 145         kname = (char *)result->iname;
 146         result->name = kname;
 147
 148         len = strncpy_from_user(kname, filename, EMBEDDED_NAME_MAX);
 149         if (unlikely(len < 0)) {
 150                 __putname(result);
 151                 return ERR_PTR(len);
 152         }
 153
 154         /*
 155          * Uh-oh. We have a name that's approaching PATH_MAX. Allocate a
 156          * separate struct filename so we can dedicate the entire
 157          * names_cache allocation for the pathname, and re-do the copy from
 158          * userland.
 159          */
 160         if (unlikely(len == EMBEDDED_NAME_MAX)) {
 161                 const size_t size = offsetof(struct filename, iname[1]);
 162                 kname = (char *)result;
 163
 164                 /*
 165                  * size is chosen that way we to guarantee that
 166                  * result->iname[0] is within the same object and that
 167                  * kname can't be equal to result->iname, no matter what.
 168                  */
 169                 result = kzalloc(size, GFP_KERNEL);
 170                 if (unlikely(!result)) {
 171                         __putname(kname);
 172                         return ERR_PTR(-ENOMEM);
 173                 }
 174                 result->name = kname;
 175                 len = strncpy_from_user(kname, filename, PATH_MAX);
 176                 if (unlikely(len < 0)) {
 177                         __putname(kname);
 178                         kfree(result);
 179                         return ERR_PTR(len);
 180                 }
 181                 if (unlikely(len == PATH_MAX)) {
 182                         __putname(kname);
 183                         kfree(result);
 184                         return ERR_PTR(-ENAMETOOLONG);
 185                 }
 186         }
 187
 188         result->refcnt = 1;
 189         /* The empty path is special. */
 190         if (unlikely(!len)) {
 191                 if (empty)
 192                         *empty = 1;
 193                 if (!(flags & LOOKUP_EMPTY)) {
 194                         putname(result);
 195                         return ERR_PTR(-ENOENT);
 196                 }
 197         }
 198
 199         result->uptr = filename;
 200         result->aname = NULL;
 201         audit_getname(result);
 202         return result;
 203 }
```

## Overview


## Analysis
#### parameters
```c
 126 struct filename *
 127 getname_flags(const char __user *filename, int flags, int *empty)
```

* const char __user *filename
* int flags
* int *empty

***

```c
 129         struct filename *result;
 130         char *kname;
 131         int len;
```
* 필요한 변수들을 선언한다.

#### [[__getname()|__getname()]]
```c
 137         result = __getname();
 138         if (unlikely(!result))
 139                 return ERR_PTR(-ENOMEM);
```
새로운 file 이름을 캐싱하기 위하여 name_cachep 슬랩할당자에 메모리 공간 할당을 요청한다.

#### [[__putname(name)|__putname(name)]]
```c
 141         /*
 142          * First, try to embed the struct filename inside the names_cache
 143          * allocation
 144          */
 145         kname = (char *)result->iname;
 146         result->name = kname;
 147
 148         len = strncpy_from_user(kname, filename, EMBEDDED_NAME_MAX);
 149         if (unlikely(len < 0)) {
 150                 __putname(result);
 151                 return ERR_PTR(len);
 152         }
 153
 154         /*
 155          * Uh-oh. We have a name that's approaching PATH_MAX. Allocate a
 156          * separate struct filename so we can dedicate the entire
 157          * names_cache allocation for the pathname, and re-do the copy from
 158          * userland.
 159          */
 160         if (unlikely(len == EMBEDDED_NAME_MAX)) {
 161                 const size_t size = offsetof(struct filename, iname[1]);
 162                 kname = (char *)result;
 163
 164                 /*
 165                  * size is chosen that way we to guarantee that
 166                  * result->iname[0] is within the same object and that
 167                  * kname can't be equal to result->iname, no matter what.
 168                  */
 169                 result = kzalloc(size, GFP_KERNEL);
 170                 if (unlikely(!result)) {
 171                         __putname(kname);
 172                         return ERR_PTR(-ENOMEM);
 173                 }
 174                 result->name = kname;
 175                 len = strncpy_from_user(kname, filename, PATH_MAX);
 176                 if (unlikely(len < 0)) {
 177                         __putname(kname);
 178                         kfree(result);
 179                         return ERR_PTR(len);
 180                 }
 181                 if (unlikely(len == PATH_MAX)) {
 182                         __putname(kname);
 183                         kfree(result);
 184                         return ERR_PTR(-ENAMETOOLONG);
 185                 }
 186         }
 187
```