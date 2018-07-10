## Code
```c
/* fs/namei.c */
3558 static struct file *path_openat(struct nameidata *nd,
3559                         const struct open_flags *op, unsigned flags)
3560 {
3561         const char *s;
3562         struct file *file;
3563         int opened = 0;
3564         int error;
3565
3566         file = get_empty_filp();
3567         if (IS_ERR(file))
3568                 return file;
3569
3570         file->f_flags = op->open_flag;
3571
3572         if (unlikely(file->f_flags & __O_TMPFILE)) {
3573                 error = do_tmpfile(nd, flags, op, file, &opened);
3574                 goto out2;
3575         }
3576
3577         if (unlikely(file->f_flags & O_PATH)) {
3578                 error = do_o_path(nd, flags, file);
3579                 if (!error)
3580                         opened |= FILE_OPENED;
3581                 goto out2;
3582         }
3583
3584         s = path_init(nd, flags);
3585         if (IS_ERR(s)) {
3586                 put_filp(file);
3587                 return ERR_CAST(s);
3588         }
3589         while (!(error = link_path_walk(s, nd)) &&
3590                 (error = do_last(nd, file, op, &opened)) > 0) {
3591                 nd->flags &= ~(LOOKUP_OPEN|LOOKUP_CREATE|LOOKUP_EXCL);
3592                 s = trailing_symlink(nd);
3593                 if (IS_ERR(s)) {
3594                         error = PTR_ERR(s);
3595                         break;
3596                 }
3597         }
3598         terminate_walk(nd);
3599 out2:
3600         if (!(opened & FILE_OPENED)) {
3601                 BUG_ON(!error);
3602                 put_filp(file);
3603         }
3604         if (unlikely(error)) {
3605                 if (error == -EOPENSTALE) {
3606                         if (flags & LOOKUP_RCU)
3607                                 error = -ECHILD;
3608                         else
3609                                 error = -ESTALE;
3610                 }
3611                 file = ERR_PTR(error);
3612         }
3613         return file;
3614 }
```

## Overview

nameidata 정보를 기반으로 경로를 탐색하고 마지막 요소를 오픈함

## Analysis

> _경로명 탐색은 본질적으로 nameidata 구조체를 설정하고, link_path_walk()를 호출하는 것이다._

```c
3566         file = get_empty_filp();
3567         if (IS_ERR(file))
3568                 return file;
3569
3570         file->f_flags = op->open_flag;
```

* path_openat함수의 리턴값으로 사용할 파일 구조체를 생성하고 flag 정보를 채움
* path_openat은 open_flag에 따라 그 동작이 3가지 경우로 달라짐
  * __O_TMPFILE : 임시파일인 경우
  ```c
  3572         if (unlikely(file->f_flags & __O_TMPFILE)) {
  3573                 error = do_tmpfile(nd, flags, op, file, &opened);
  3574                 goto out2;
  3575         }
  ```

  * O_PATH : 파일시스템 트리 상의 특정 위치를 나타내거나, 순수한 파일 디스크립터 레벨에서 수행할 수 있는 동작(close, fcntl, dup 등 ...)만을 허용하는 파일 디스크립터를 얻기위한 경우
  ```c
  3577         if (unlikely(file->f_flags & O_PATH)) {
  3578                 error = do_o_path(nd, flags, file);
  3579                 if (!error)
  3580                         opened |= FILE_OPENED;
  3581                 goto out2;
  3582         }
  ```

  * 그 외의 경우
  ```c
  3584         s = path_init(nd, flags);
  3585         if (IS_ERR(s)) {
  3586                 put_filp(file);
  3587                 return ERR_CAST(s);
  3588         }
  3589         while (!(error = link_path_walk(s, nd)) &&
  3590                 (error = do_last(nd, file, op, &opened)) > 0) {
  3591                 nd->flags &= ~(LOOKUP_OPEN|LOOKUP_CREATE|LOOKUP_EXCL);
  3592                 s = trailing_symlink(nd);
  3593                 if (IS_ERR(s)) {
  3594                         error = PTR_ERR(s);
  3595                         break;
  3596                 }
  3597         }
  3598         terminate_walk(nd);
  ```
  여기서부터 👍 

```c
3599 out2:
3600         if (!(opened & FILE_OPENED)) {
3601                 BUG_ON(!error);
3602                 put_filp(file);
3603         }
3604         if (unlikely(error)) {
3605                 if (error == -EOPENSTALE) {
3606                         if (flags & LOOKUP_RCU)
3607                                 error = -ECHILD;
3608                         else
3609                                 error = -ESTALE;
3610                 }
3611                 file = ERR_PTR(error);
3612         }
3613         return file;
3614 }
```

#### parameters 

* nd : 경로탐색 작업의 컨텍스트
* op : [[open_flags|struct open_flags]]
* flags : 