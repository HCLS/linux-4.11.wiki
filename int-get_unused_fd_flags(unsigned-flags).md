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

## Analysis
#### parameters 
* unsigned flags

#### [[__alloc_fd(current->files, 0, rlimit(RLIMIT_NOFILE), flags)|__alloc_fd(current->files, 0, rlimit(RLIMIT_NOFILE), flags)]]