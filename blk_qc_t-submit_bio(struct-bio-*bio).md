## Code
```c
/* block/blk-core.c */
2060 /**
2061  * submit_bio - submit a bio to the block device layer for I/O
2062  * @bio: The &struct bio which describes the I/O
2063  *
2064  * submit_bio() is very similar in purpose to generic_make_request(), and
2065  * uses that function to do most of the work. Both are fairly rough
2066  * interfaces; @bio must be presetup and ready for I/O.
2067  *
2068  */
2069 blk_qc_t submit_bio(struct bio *bio)
2070 {
2071         /*
2072          * If it's a regular read/write or a barrier with data attached,
2073          * go through the normal accounting stuff before submission.
2074          */
2075         if (bio_has_data(bio)) {
2076                 unsigned int count;
2077
2078                 if (unlikely(bio_op(bio) == REQ_OP_WRITE_SAME))
2079                         count = bdev_logical_block_size(bio->bi_bdev) >> 9;
2080                 else
2081                         count = bio_sectors(bio);
2082
2083                 if (op_is_write(bio_op(bio))) {
2084                         count_vm_events(PGPGOUT, count);
2085                 } else {
2086                         task_io_account_read(bio->bi_iter.bi_size);
2087                         count_vm_events(PGPGIN, count);
2088                 }
2089
2090                 if (unlikely(block_dump)) {
2091                         char b[BDEVNAME_SIZE];
2092                         printk(KERN_DEBUG "%s(%d): %s block %Lu on %s (%u sectors)\n",
2093                         current->comm, task_pid_nr(current),
2094                                 op_is_write(bio_op(bio)) ? "WRITE" : "READ",
2095                                 (unsigned long long)bio->bi_iter.bi_sector,
2096                                 bdevname(bio->bi_bdev, b),
2097                                 count);
2098                 }
2099         }
2100
2101         return generic_make_request(bio);
2102 }
2103 EXPORT_SYMBOL(submit_bio);
```

## Overview
[[generic_make_request|blk_qc_t generic_make_request(struct bio *bio)]]

## Analysis


## Parameters