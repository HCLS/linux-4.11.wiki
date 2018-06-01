## Code

```C
/* include/linux/fdtable.h */
 43 /*
 44  * Open file table structure
 45  */
 46 struct files_struct {
 47   /*
 48    * read mostly part
 49    */
 50         atomic_t count;
 51         bool resize_in_progress;
 52         wait_queue_head_t resize_wait;
 53
 54         struct fdtable __rcu *fdt;
 55         struct fdtable fdtab;
 56   /*
 57    * written part on a separate cache line in SMP
 58    */
 59         spinlock_t file_lock ____cacheline_aligned_in_smp;
 60         unsigned int next_fd;
 61         unsigned long close_on_exec_init[1];
 62         unsigned long open_fds_init[1];
 63         unsigned long full_fds_bits_init[1];
 64         struct file __rcu * fd_array[NR_OPEN_DEFAULT];
 65 };
```

## Overview

## Analysis

#### Members 

* count:
* resize_in_progress:
* resize_wait:
* fdt: struct fdtable을 가리키는 포인터(확장되기 전에는 내장 fdtab)
* fdtab: 초기 파일 디스크립터 테이블(확장되기 전까지 사용)
* ____cacheline_aligned_in_smp:
* next_fd:
* close_on_exec_init[1]:
* open_fds_init[1]:
* full_fds_bits_init[1]: 
* fd_array[NR_OPEN_DEFAULT]: 초기 파일 포인터 테이블(확장되기 전까지 사용, NR_OPEN_DEFAULT(BITS_PER_LONG) 크기만큼 확보)
