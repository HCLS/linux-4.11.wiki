## Code
```c
/* fs/open.c */
1036 long do_sys_open(int dfd, const char __user *filename, int flags, umode_t mode)
1037 {
1038         struct open_flags op;
1039         int fd = build_open_flags(flags, mode, &op);
1040         struct filename *tmp;
1041
1042         if (fd)
1043                 return fd;
1044
1045         tmp = getname(filename);
1046         if (IS_ERR(tmp))
1047                 return PTR_ERR(tmp);
1048
1049         fd = get_unused_fd_flags(flags);
1050         if (fd >= 0) {
1051                 struct file *f = do_filp_open(dfd, tmp, &op);
1052                 if (IS_ERR(f)) {
1053                         put_unused_fd(fd);
1054                         fd = PTR_ERR(f);
1055                 } else {
1056                         fsnotify_open(f);
1057                         fd_install(fd, f);
1058                 }
1059         }
1060         putname(tmp);
1061         return fd;
1062 }
```

## Overview

* 경로명을 기반으로 open하고자 하는 파일을 탐색함. 탐색된 파일의 정보를 바탕으로 파일 구조체를 생성하고 주소값을 비어있는 파일 디스크립터 배열에 저장함. 저장된 파일 디스크립터 배열의 인덱스인 fd를 리턴함

## Analysis
#### parameters
```c
1036 long do_sys_open(int dfd, const char __user *filename, int flags, umode_t mode)
```

* int dfd
* const char __user *filename
* int flags
* umode_t mode

***


#### [[static inline int build_open_flags(int flags, umode_t mode, struct open_flags *op)|static inline int build_open_flags(int flags, umode_t mode, struct open_flags *op)]]
```c
1038         struct open_flags op;
1039         int fd = build_open_flags(flags,mode,&op);
```
* file을 open할때 사용된 flags, mode에 대한 정보를 추출해서 가공함
* [[op|struct open_flags]]의 필드를 채움



#### [[struct filename * getname(const char __user * filename)|struct filename * getname(const char __user * filename)]]
```c
1040         struct filename *tmp;
1041
1042         if (fd)
1043                 return fd;
1044
1045         tmp = getname(filename);
1046         if (IS_ERR(tmp))
1047                 return PTR_ERR(tmp);
```
* fd값을 비교하여 build_open_flags가 제대로 수행되었는지 확인함
* 유저영역으로부터 커널영역으로 file path를 복사함

```c
1049         fd = get_unused_fd_flags(flags);
1050         if (fd >= 0) {
1051                 struct file *f = do_filp_open(dfd, tmp, &op);
1052                 if (IS_ERR(f)) {
1053                         put_unused_fd(fd);
1054                         fd = PTR_ERR(f);
1055                 } else {
1056                         fsnotify_open(f);
1057                         fd_install(fd, f);
1058                 }
1059         }
1060         putname(tmp);
1061         return fd;
1062 }
```

* [[get_unused_fd_flags(flags)|int get_unused_fd_flags(unsigned flags)]]를 이용해 사용중이지 않은 fd 확보
* [[do_filp_open(dfd, tmp, &op)|struct file *do_filp_open(int dfd, struct filename *pathname, const struct open_flags *op)]]을 이용해서 file 이름을 기반으로 [[struct file|struct file]]을 생성
* [[fd_install(fd, f)|void fd_install(unsigned int fd, struct file *file)]]를 이용하여 생성된 file의 주소값을 fd_array에 설치

