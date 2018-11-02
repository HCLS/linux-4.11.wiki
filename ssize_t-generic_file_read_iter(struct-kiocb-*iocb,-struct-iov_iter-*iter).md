## Code

``` c
/* mm/filemap.c */
2015 /**
2016  * generic_file_read_iter - generic filesystem read routine
2017  * @iocb:       kernel I/O control block
2018  * @iter:       destination for the data read
2019  *
2020  * This is the "read_iter()" routine for all filesystems
2021  * that can use the page cache directly.
2022  */
2023 ssize_t
2024 generic_file_read_iter(struct kiocb *iocb, struct iov_iter *iter)
2025 {
2026         struct file *file = iocb->ki_filp;
2027         ssize_t retval = 0;
2028         size_t count = iov_iter_count(iter);
2029
2030         if (!count)
2031                 goto out; /* skip atime */
2032
2033         if (iocb->ki_flags & IOCB_DIRECT) {
2034                 struct address_space *mapping = file->f_mapping;
2035                 struct inode *inode = mapping->host;
2036                 struct iov_iter data = *iter;
2037                 loff_t size;
2038
2039                 size = i_size_read(inode);
2040                 retval = filemap_write_and_wait_range(mapping, iocb->ki_pos,
2041                                         iocb->ki_pos + count - 1);
2042                 if (retval < 0)
2043                         goto out;
2044
2045                 file_accessed(file);
2046
2047                 retval = mapping->a_ops->direct_IO(iocb, &data);
2048                 if (retval >= 0) {
2049                         iocb->ki_pos += retval;
2050                         iov_iter_advance(iter, retval);
2051                 }
2052
2053                 /*
2054                  * Btrfs can have a short DIO read if we encounter
2055                  * compressed extents, so if there was an error, or if
2056                  * we've already read everything we wanted to, or if
2057                  * there was a short read because we hit EOF, go ahead
2058                  * and return.  Otherwise fallthrough to buffered io for
2059                  * the rest of the read.  Buffered reads will not work for
2060                  * DAX files, so don't bother trying.
2061                  */
2062                 if (retval < 0 || !iov_iter_count(iter) || iocb->ki_pos >= size ||
2063                     IS_DAX(inode))
2064                         goto out;
2065         }
2066
2067         retval = do_generic_file_read(file, &iocb->ki_pos, iter, retval);
2068 out:
2069         return retval;
2070 }
```

## Overview

## Analysis

count가 0인 경우, 읽는 크기가 없는 경우이므로 종료함

```c
2033         if (iocb->ki_flags & IOCB_DIRECT) {
...
2039                 size = i_size_read(inode);
2040                 retval = filemap_write_and_wait_range(mapping, iocb->ki_pos,
2041                                         iocb->ki_pos + count - 1);
2042                 if (retval < 0)
2043                         goto out;
2044
2045                 file_accessed(file);
```
* IOCB_DIRECT 플래그가 설정되어있는 경우, 페이지 캐시를 거치지 않고 I/O를 함
* i_size_read 함수를 이용하여 inode의 크기를 가져옴
* filemap_write_and_wait_range 함수를 이용하여 읽고자 하는 구간의 페이지 캐시에 dirty 페이지가 존재하면 저장장치에 write back하고 write back의 완료를 기다림으로써 디스크상의 데이터를 최신 데이터로 만듬
* file_accessed 함수를 이용하여 파일 접근시간 갱신

```c
2047                 retval = mapping->a_ops->direct_IO(iocb, &data);
2048                 if (retval >= 0) {
2049                         iocb->ki_pos += retval;
2050                         iov_iter_advance(iter, retval);
2051                 }
...
2065         }
```

* Direct IO의 VFS 하위 계층 설명은 ext2를 예시로 함
* Direct IO는 파일시스템의 블록단위(로컬파일시스템 생성 시 지정)가 아니라 디바이스의 블록단위 경계(보통 512 byte)에 대해서도 처리를 허용함. 로컬파일시스템에 구현된 [[direct_IO|static ssize_t ext2_direct_IO(struct kiocb *iocb, struct iov_iter *iter)]] 함수를 통해 __blockdev_direct_IO 함수를 호출하며 이 때 파일시스템의 블록을 확인할 수 있는 ~_get_block 함수를 넘겨줌. __blockdev_direct_IO 함수는 ~_get_block 함수를 이용하여 프로세스 공간의 주소와 파일 오프셋(mapping)을 디바이스 블록 단위로 경계를 체크하고 필요한 자원을 lock 처리함

```c
2067         retval = do_generic_file_read(file, &iocb->ki_pos, iter, retval);
```

* Direct IO를 수행하지 않는 일반적인 경우, [[do_generic_file_read|static ssize_t do_generic_file_read(struct file *filp, loff_t *ppos, struct iov_iter *iter, ssize_t written)]]를 수행하여 파일을 읽어 유저 영역으로 정보를 복사함

## Parameter
