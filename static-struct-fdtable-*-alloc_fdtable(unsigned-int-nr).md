```c
 104 static struct fdtable * alloc_fdtable(unsigned int nr)
 105 {
 106         struct fdtable *fdt;
 107         void *data;
 108
 109         /*
 110          * Figure out how many fds we actually want to support in this fdtable.
 111          * Allocation steps are keyed to the size of the fdarray, since it
 112          * grows far faster than any of the other dynamic data. We try to fit
 113          * the fdarray into comfortable page-tuned chunks: starting at 1024B
 114          * and growing in powers of two from there on.
 115          */
 116         nr /= (1024 / sizeof(struct file *));
 117         nr = roundup_pow_of_two(nr + 1);
 118         nr *= (1024 / sizeof(struct file *));
 119         /*
 120          * Note that this can drive nr *below* what we had passed if sysctl_nr_open
 121          * had been set lower between the check in expand_files() and here.  Deal
 122          * with that in caller, it's cheaper that way.
 123          *
 124          * We make sure that nr remains a multiple of BITS_PER_LONG - otherwise
 125          * bitmaps handling below becomes unpleasant, to put it mildly...
 126          */
 127         if (unlikely(nr > sysctl_nr_open))
 128                 nr = ((sysctl_nr_open - 1) | (BITS_PER_LONG - 1)) + 1;
 129
 130         fdt = kmalloc(sizeof(struct fdtable), GFP_KERNEL_ACCOUNT);
 131         if (!fdt)
 132                 goto out;
 133         fdt->max_fds = nr;
 134         data = alloc_fdmem(nr * sizeof(struct file *));
 135         if (!data)
 136                 goto out_fdt;
 137         fdt->fd = data;
 138
 139         data = alloc_fdmem(max_t(size_t,
 140                                  2 * nr / BITS_PER_BYTE + BITBIT_SIZE(nr), L1_CACHE_BYTES));
 141         if (!data)
 142                 goto out_arr;
 143         fdt->open_fds = data;
 144         data += nr / BITS_PER_BYTE;
 145         fdt->close_on_exec = data;
 146         data += nr / BITS_PER_BYTE;
 147         fdt->full_fds_bits = data;
 148
 149         return fdt;
 150
 151 out_arr:
 152         kvfree(fdt->fd);
 153 out_fdt:
 154         kfree(fdt);
 155 out:
 156         return NULL;
 157 }
```


## Overview

## Analysis

#### Parameter
* unsigned int nr : 확보하고자 하는 파일 포인터 배열 크기

```c
 109         /*
 110          * Figure out how many fds we actually want to support in this fdtable.
 111          * Allocation steps are keyed to the size of the fdarray, since it
 112          * grows far faster than any of the other dynamic data. We try to fit
 113          * the fdarray into comfortable page-tuned chunks: starting at 1024B
 114          * and growing in powers of two from there on.
 115          */
 116         nr /= (1024 / sizeof(struct file *));
 117         nr = roundup_pow_of_two(nr + 1);
 118         nr *= (1024 / sizeof(struct file *));
```

요청된 숫자(nr)만큼의 파일 포인터를 저장할 수 있는 최소한의 1KB * (2의 거듭제곱)만큼의 단위공간 확보함. 확보된 공간의 최대 개수를 nr에 할당함
* 예시 (sizeof(struct file *) = 8, nr = 290)
  * line 116: nr = 2
  * line 117: nr = 4
  * line 118: nr = 1024
  * 1024 개의 file * 배열 생성

```c
 119         /*
 120          * Note that this can drive nr *below* what we had passed if sysctl_nr_open
 121          * had been set lower between the check in expand_files() and here.  Deal
 122          * with that in caller, it's cheaper that way.
 123          *
 124          * We make sure that nr remains a multiple of BITS_PER_LONG - otherwise
 125          * bitmaps handling below becomes unpleasant, to put it mildly...
 126          */
 127         if (unlikely(nr > sysctl_nr_open))
 128                 nr = ((sysctl_nr_open - 1) | (BITS_PER_LONG - 1)) + 1;
 129
```

* 요청된 파일 포인터 배열의 크기(nr)가 시스템 설정 최대값(sysctl_nr_open)보다 큰지 검사하는 것은 caller에서 수행됨. 하지만, caller의 검사 시점과 현재 시점 사이에 sysctl_nr_open이 변경된 경우를 대비해서, nr을 sysctl_nr_open 크기보다 크거나 같은 최소한의 BITS_PER_LONG 배수로 변경함
* sysctl_nr_open 값이 round up된 nr 값보다 작은 경우 sysctl_nr_open 크기보다 크거나 같은 최소한의 BITS_PER_LONG 배수로 변경함

```c
 130         fdt = kmalloc(sizeof(struct fdtable), GFP_KERNEL_ACCOUNT);
 131         if (!fdt)
 132                 goto out;
 133         fdt->max_fds = nr;
 134         data = alloc_fdmem(nr * sizeof(struct file *));
 135         if (!data)
 136                 goto out_fdt;
 137         fdt->fd = data;
```

생성한 파일디스크립터 테이블의 max_fds 값을 nr 값으로 저장함. 실제 파일 포인터가 저장될 배열공간을 확보한 뒤 주소값을 파일디스크립터 테이블의 fd 필드에 저장함

```c
 139         data = alloc_fdmem(max_t(size_t,
 140                                  2 * nr / BITS_PER_BYTE + BITBIT_SIZE(nr), L1_CACHE_BYTES));
 141         if (!data)
 142                 goto out_arr;
 143         fdt->open_fds = data;
 144         data += nr / BITS_PER_BYTE;
 145         fdt->close_on_exec = data;
 146         data += nr / BITS_PER_BYTE;
 147         fdt->full_fds_bits = data;
 148
 149         return fdt;
 150
```
생성된 파일 포인터 배열을 관리하기 위한 비트맵을 생성하고, 그 주소값을 파일디스크립터 테이블의 각 필드(아래 3개)에 저장함
* open_fds : 오픈 파일디스크립터에 대한 비트맵 포인터
* close_on_exec : close_on_exec 플래그가 세팅된 오픈 파일디스크립터에 대한 비트맵 포인터
* full_fds_bits : 비트맵은 long 자료형 크기를 단위로 생성 및 탐색된다. full_fds_bits는 open_fds 탐색시 탐색효율을 높히기 위해 사용된다. open_fds 비트맵 중 모든 비트가 사용중인 구간의 indices를 비트맵으로 관리한다. caller의 bitbit과 관련된 부분이며, 비트맵의 비트맵 정도로 이해하면 된다 👍 

```c
// 290에 대한 예제
 116         nr /= (1024 / sizeof(struct file *));                // nr = 2               
 117         nr = roundup_pow_of_two(nr + 1);                     // nr = 4
 118         nr *= (1024 / sizeof(struct file *));                // nr = 512

 133         fdt->max_fds = nr;                                   // fdt->max_fds = 512
 134         data = alloc_fdmem(nr * sizeof(struct file *));
 135         if (!data)
 136                 goto out_fdt;
 137         fdt->fd = data;                                      // fdt->fd = 512 x 8 = 4096
 138
 139         data = alloc_fdmem(max_t(size_t,
 140                                  2 * nr / BITS_PER_BYTE + BITBIT_SIZE(nr), L1_CACHE_BYTES));
 141         if (!data)
 142                 goto out_arr;
 143         fdt->open_fds = data;                                // fdt->open_fds => 64 bytes (할당되는 주소공간의 크기)
 144         data += nr / BITS_PER_BYTE;
 145         fdt->close_on_exec = data;                           // fdt->close_on_exec => 64 bytes 
 146         data += nr / BITS_PER_BYTE;
 147         fdt->full_fds_bits = data;                           // fdt->full_fdt_bits => 1 byte
```

