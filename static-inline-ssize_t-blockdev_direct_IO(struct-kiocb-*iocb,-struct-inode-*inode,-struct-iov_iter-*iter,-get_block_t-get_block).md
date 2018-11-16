## Code

```c
// include/linux/fs.h
2865 static inline ssize_t blockdev_direct_IO(struct kiocb *iocb,
2866                                          struct inode *inode,
2867                                          struct iov_iter *iter,
2868                                          get_block_t get_block)
2869 {
2870         return __blockdev_direct_IO(iocb, inode, inode->i_sb->s_bdev, iter,
2871                         get_block, NULL, NULL, DIO_LOCKING | DIO_SKIP_HOLES);
2872 }

// fs/direct-io.c
1328 ssize_t __blockdev_direct_IO(struct kiocb *iocb, struct inode *inode,
1329                              struct block_device *bdev, struct iov_iter *iter,
1330                              get_block_t get_block,
1331                              dio_iodone_t end_io, dio_submit_t submit_io,
1332                              int flags)
1333 {
1334         /*
1335          * The block device state is needed in the end to finally
1336          * submit everything.  Since it's likely to be cache cold
1337          * prefetch it here as first thing to hide some of the
1338          * latency.
1339          *
1340          * Attempt to prefetch the pieces we likely need later.
1341          */
1342         prefetch(&bdev->bd_disk->part_tbl);
1343         prefetch(bdev->bd_queue);
1344         prefetch((char *)bdev->bd_queue + SMP_CACHE_BYTES);
1345
1346         return do_blockdev_direct_IO(iocb, inode, bdev, iter, get_block,
1347                                      end_io, submit_io, flags);
1348 }
```

## Overview
* prefetch 생략
* [[do_blockdev_direct_IO|do_blockdev_direct_IO(struct kiocb *iocb, struct inode *inode, struct block_device *bdev, struct iov_iter *iter, get_block_t get_block, dio_iodone_t end_io, dio_submit_t submit_io, int flags)]] 호출
