## Code

```C
/* fs/open.c */
1072 SYSCALL_DEFINE3(open, const char __user *, filename, int, flags, umode_t, mode)
1073 {
1074     if (force_o_largefile())
1075         flags |= O_LARGEFILE;
1076
1077     return do_sys_open(AT_FDCWD, filename, flags, mode);
1078 }
```

## Overview

> _Open routine 분석의 시작점_


## Analysis

* 인자로 받은 file 경로를 cwd로부터 찾아서 open한 뒤 fd를 리턴함

#### parameters 
```c
1072 SYSCALL_DEFINE3(open, const char __user *, filename, int, flags, umode_t, mode)
```

* open : system call로 등록하려는 함수이름 
* const char __user * : filename의 타입
* filename : open 하려는 파일명
* int : flags의 타입
* flags : open flags, ex) O_CREAT | O_RDWR etc. 
* umode_t : mode의 타입
* mode : mode

***

#### [[force_o_largefile()|force_o_largefile()]]

```C
1074     if (force_o_largefile())
1075         flags |= O_LARGEFILE;
```
offset 크기 설정

#### [[do_sys_open(AT_FDCWD, filename, flags, mode)|long do_sys_open(int dfd, const char __user *filename, int flags, umode_t mode)]]

