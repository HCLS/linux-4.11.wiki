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

bitbit을 통해서 파일 디스크립터 비트맵 중 사용되지 않는 비트가 포함된 첫번째 구간의 시작 인덱스를 start로 지정함
start 인덱스부터 그 구간에서 처음으로 사용중이지 않은 인덱스를 반환함