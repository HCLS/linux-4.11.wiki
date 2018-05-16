## Code
```c
/* fs/file.c */
480 static unsigned int find_next_fd(struct fdtable *fdt, unsigned int start)
481 {
482         unsigned int maxfd = fdt->max_fds;
483         unsigned int maxbit = maxfd / BITS_PER_LONG;
484         unsigned int bitbit = start / BITS_PER_LONG;
485
486         bitbit = find_next_zero_bit(fdt->full_fds_bits, maxbit, bitbit) * BITS_PER_LONG;
487         if (bitbit > maxfd)
488                 return maxfd;
489         if (bitbit > start)
490                 start = bitbit;
491         return find_next_zero_bit(fdt->open_fds, maxfd, start);
492 }
```

## Overview


## Analysis


#### parameters 
* struct fdtable *fdt : file descriptor table
* unsigned int start : 검색을 시작할 인덱스


[[find_next_zero_bit|unsigned long find_next_zero_bit(const unsigned long *addr, unsigned long size, unsigned long offset)]]
