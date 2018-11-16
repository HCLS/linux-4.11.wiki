## Code

```c
fs/ext2/inode.c
 929 static ssize_t
 930 ext2_direct_IO(struct kiocb *iocb, struct iov_iter *iter)
 931 {
 932         struct file *file = iocb->ki_filp;
 933         struct address_space *mapping = file->f_mapping;
 934         struct inode *inode = mapping->host;
 935         size_t count = iov_iter_count(iter);
 936         loff_t offset = iocb->ki_pos;
 937         ssize_t ret;
 938
 939         if (WARN_ON_ONCE(IS_DAX(inode)))
 940                 return -EIO;
 941
 942         ret = blockdev_direct_IO(iocb, inode, iter, ext2_get_block);
 943         if (ret < 0 && iov_iter_rw(iter) == WRITE)
 944                 ext2_write_failed(mapping, offset + count);
 945         return ret;
 946 }
```

## Overview
* (ext2로 설명) VFS 함수인 [[blockdev_direct_IO|static inline ssize_t blockdev_direct_IO(struct kiocb *iocb, struct inode *inode, struct iov_iter *iter, get_block_t get_block)]]가 디바이스 블록단위 경계까지 맞춰줄 수 있도록 [[ext2_get_block|int ext2_get_block(struct inode *inode, sector_t iblock, struct buffer_head *bh_result, int create)]] 함수 포인터를 인자로 사용함

