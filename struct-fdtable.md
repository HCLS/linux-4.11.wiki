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
- fd : [[files_struct|struct files_struct]]의 fd_array 혹은 fdt를 가리킴
  * fd_array : fdtable이 한번도 확장되지 않았던 경우
  * fdt : fdtable이 확장되었던 경우  
- close_on_exec : 미지의 영역
- open_fds
- full_fds_bits
- rcu

