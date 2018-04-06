## Code

```C
/* fs/internal.h */
 99 struct open_flags {
100         int open_flag;
101         umode_t mode;
102         int acc_mode;
103         int intent;
104         int lookup_flags;
105 };
```

## Overview
파일 open에 대한 flag 홀더, 매 open시 생성


## Analysis

#### Members 

* open_flags : open flag(O_CREAT|O_RDONLY...)
* mode : file의 mode(drwxrwxr-x, -rw-rw-r--...)
* acc_mode : O_RDONLY, O_WRONLY, O_RDWR
* intent : 
* lookup_flags : 
