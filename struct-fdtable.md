```c
/* /include/linux/fdtable.h */
struct fdtable {
	unsigned int max_fds;
	struct file __rcu **fd;      /* current fd array */
	unsigned long *close_on_exec;
	unsigned long *open_fds;
	unsigned long *full_fds_bits;
	struct rcu_head rcu;
};
```

## Overview

## Analysis

### Member
- max_fds : 현재 fdtable에서 가장 큰 index
- fd : [[files_struct|struct files_struct]]의 fd_array
- close_on_exec : 미지의 영역
- open_fds
- full_fds_bits
- rcu

