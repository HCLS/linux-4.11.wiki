## Code
```c
/* fs/file.c */
560 int get_unused_fd_flags(unsigned flags)
561 {
562         return __alloc_fd(current->files, 0, rlimit(RLIMIT_NOFILE), flags);
563 }
564 EXPORT_SYMBOL(get_unused_fd_flags);
```

## Overview
현재 프로세스의 files_struct로 부터 사용중이지 않은 fd를 찾음
fd 탐색은 0번부터 rlimit(RLIMIT_NOFILE)(설정된 fd 최대값)까지 실행

## Analysis
#### parameters 
* unsigned flags

#### [[__alloc_fd(current->files, 0, rlimit(RLIMIT_NOFILE), flags)|int __alloc_fd(struct files_struct *files, unsigned start, unsigned end, unsigned flags)]]