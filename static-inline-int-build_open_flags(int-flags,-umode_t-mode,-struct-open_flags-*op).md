## Code
```c
/* fs/open.c */
 898 static inline int build_open_flags(int flags, umode_t mode, struct open_flags *op)
 899 {
 900         int lookup_flags = 0;
 901         int acc_mode = ACC_MODE(flags);
 902
 903         if (flags & (O_CREAT | __O_TMPFILE))
 904                 op->mode = (mode & S_IALLUGO) | S_IFREG;
 905         else
 906                 op->mode = 0;
 907
 908         /* Must never be set by userspace */
 909         flags &= ~FMODE_NONOTIFY & ~O_CLOEXEC;
 910
 911         /*
 912          * O_SYNC is implemented as __O_SYNC|O_DSYNC.  As many places only
 913          * check for O_DSYNC if the need any syncing at all we enforce it's
 914          * always set instead of having to deal with possibly weird behaviour
 915          * for malicious applications setting only __O_SYNC.
 916          */
 917         if (flags & __O_SYNC)
 918                 flags |= O_DSYNC;
 919
 920         if (flags & __O_TMPFILE) {
 921                 if ((flags & O_TMPFILE_MASK) != O_TMPFILE)
 922                         return -EINVAL;
 923                 if (!(acc_mode & MAY_WRITE))
 924                         return -EINVAL;
 925         } else if (flags & O_PATH) {
 926                 /*
 927                  * If we have O_PATH in the open flag. Then we
 928                  * cannot have anything other than the below set of flags
 929                  */
 930                 flags &= O_DIRECTORY | O_NOFOLLOW | O_PATH;
 931                 acc_mode = 0;
 932         }
 933
 934         op->open_flag = flags;
 935
 936         /* O_TRUNC implies we need access checks for write permissions */
 937         if (flags & O_TRUNC)
 938                 acc_mode |= MAY_WRITE;
 939
 940         /* Allow the LSM permission hook to distinguish append
 941            access from general write access. */
 942         if (flags & O_APPEND)
 943                 acc_mode |= MAY_APPEND;
 944
 945         op->acc_mode = acc_mode;
 946
 947         op->intent = flags & O_PATH ? 0 : LOOKUP_OPEN;
 948
 949         if (flags & O_CREAT) {
 950                 op->intent |= LOOKUP_CREATE;
 951                 if (flags & O_EXCL)
 952                         op->intent |= LOOKUP_EXCL;
 953         }
 954
 955         if (flags & O_DIRECTORY)
 956                 lookup_flags |= LOOKUP_DIRECTORY;
 957         if (!(flags & O_NOFOLLOW))
 958                 lookup_flags |= LOOKUP_FOLLOW;
 959         op->lookup_flags = lookup_flags;
 960         return 0;
 961 }
```

## Overview
인자로 넘어온 mode와 flags를 파싱하여 open_flags값을 채운다.

## Analysis
#### parameters 
* int flags : 
* umode_t mode
* struct open_flags *op

***

#### #define ACC_MODE(x) ("\004\002\006\006"[(x)&O_ACCMODE])
```c
 900         int lookup_flags = 0;
 901         int acc_mode = ACC_MODE(flags);
```
* 인자로 받은 flags로 부터 O_ACCMODE (O_RDONLY, O_WRONLY. O_RDWR)에 해당하는 비트를 추출

#### op->mode 세팅
```c
 903         if (flags & (O_CREAT | __O_TMPFILE))
 904                 op->mode = (mode & S_IALLUGO) | S_IFREG;
 905         else
 906                 op->mode = 0;
```
* 만약 플래그가 CREAT거나 TMPFILE인 경우 인자로 받은 mode로 부터 S_IALLUGO (S_ISUID|S_ISGID|S_ISVTX(sticky bit)|S_IRWXUGO(0777))에 해당하는 비트를 추출한 뒤 일반 파일 flag (S_IFREG)를 추가하여 op->mode에 세팅

#### flag 예외처리
```c
 908         /* Must never be set by userspace */
 909         flags &= ~FMODE_NONOTIFY & ~O_CLOEXEC;
```
* FMODE_NONOTIFY와 O_CLOEXEC flag는 유저 스페이스에서 설정되서는 안되는 플래그 이므로 0으로 세팅


#### flag 유효성 검사
```c
 920         if (flags & __O_TMPFILE) {
 921                 if ((flags & O_TMPFILE_MASK) != O_TMPFILE)
 922                         return -EINVAL;
 923                 if (!(acc_mode & MAY_WRITE))
 924                         return -EINVAL;
 925         } else if (flags & O_PATH) {
 926                 /*
 927                  * If we have O_PATH in the open flag. Then we
 928                  * cannot have anything other than the below set of flags
 929                  */
 930                 flags &= O_DIRECTORY | O_NOFOLLOW | O_PATH;
 931                 acc_mode = 0;
 932         }
```
* 임시파일과 파일경로 플래그 유효성 검사

#### op->open_flag 세팅
```C
 934         op->open_flag = flags;
```

#### acc_mode 세팅 
```c
 936         /* O_TRUNC implies we need access checks for write permissions */
 937         if (flags & O_TRUNC)
 938                 acc_mode |= MAY_WRITE;
 939
 940         /* Allow the LSM permission hook to distinguish append
 941            access from general write access. */
 942         if (flags & O_APPEND)
 943                 acc_mode |= MAY_APPEND;
 944
 945         op->acc_mode = acc_mode;
```

#### op->intent 세팅
```c
 947         op->intent = flags & O_PATH ? 0 : LOOKUP_OPEN;
 948
 949         if (flags & O_CREAT) {
 950                 op->intent |= LOOKUP_CREATE;
 951                 if (flags & O_EXCL)
 952                         op->intent |= LOOKUP_EXCL;
 953         }
```
* O_PATH인 경우 0으로 세팅, 아닌경우 LOOKUP_OPEN 세팅
  * O_PATH : 파일시스템 트리 상의 특정 위치를 나타내거나, 순수한 파일 디스크립터 레벨에서 수행할 수 있는 동작(close, fcntl, dup 등 ...)만을 허용하는 파일 디스크립터를 얻기위해 사용
  * O_PATH가 O_NOFOLLOW와 같이 쓰이면, dirfd로써 사용이 가능하다. fchownat, fstatat, linkat, readlinkat 이 시스템콜들을 symbolic link에 한해서 enpty path와 함께 사용 가능
  * O_PATH가 O_DIRECTORY와 같이 쓰이면, dirfd로써 사용이 가능하다. 디렉토리에 대해서 fstatat을 empty path와 함께 사용가능 
  * empty path는 dirfd의 처리를 위해 사용
* O_CREAT인 경우 LOOKUP_CREATE 세팅
* O_EXCL인 경우 LOOKUP_EXCL 세팅

cf) intent는 파일에 대해서 정말 수행하고자 하는 동작(create, open, execute ...)을 암시


#### op->lookup_flags 세팅
```c
 955         if (flags & O_DIRECTORY)
 956                 lookup_flags |= LOOKUP_DIRECTORY;
 957         if (!(flags & O_NOFOLLOW))
 958                 lookup_flags |= LOOKUP_FOLLOW;
 959         op->lookup_flags = lookup_flags;
```
* 플래그에 디렉토리나 링크 비트가 세팅되어있는지 확인하여 lookup_flags를 세팅
  * LOOKUP_DIRECTORY : 디렉토리를 오픈하려는 경우  
  * LOOKUP_FOLLOW : 심볼릭 링크를 오픈하려는 경우
