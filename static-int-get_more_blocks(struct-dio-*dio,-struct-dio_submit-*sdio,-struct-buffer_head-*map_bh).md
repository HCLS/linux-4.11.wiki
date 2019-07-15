## Code
```c
/* fs/direct-io.c */
 587 /*
 588  * Call into the fs to map some more disk blocks.  We record the current number
 589  * of available blocks at sdio->blocks_available.  These are in units of the
 590  * fs blocksize, i_blocksize(inode).
 591  *
 592  * The fs is allowed to map lots of blocks at once.  If it wants to do that,
 593  * it uses the passed inode-relative block number as the file offset, as usual.
 594  *
 595  * get_block() is passed the number of i_blkbits-sized blocks which direct_io
 596  * has remaining to do.  The fs should not map more than this number of blocks.
 597  *
 598  * If the fs has mapped a lot of blocks, it should populate bh->b_size to
 599  * indicate how much contiguous disk space has been made available at
 600  * bh->b_blocknr.
 601  *
 602  * If *any* of the mapped blocks are new, then the fs must set buffer_new().
 603  * This isn't very efficient...
 604  *
 605  * In the case of filesystem holes: the fs may return an arbitrarily-large
 606  * hole by returning an appropriate value in b_size and by clearing
 607  * buffer_mapped().  However the direct-io code will only process holes one
 608  * block at a time - it will repeatedly call get_block() as it walks the hole.
 609  */
 610 static int get_more_blocks(struct dio *dio, struct dio_submit *sdio,
 611                            struct buffer_head *map_bh)
 612 {
 613         int ret;
 614         sector_t fs_startblk;   /* Into file, in filesystem-sized blocks */
 615         sector_t fs_endblk;     /* Into file, in filesystem-sized blocks */
 616         unsigned long fs_count; /* Number of filesystem-sized blocks */
 617         int create;
 618         unsigned int i_blkbits = sdio->blkbits + sdio->blkfactor;
 619
 620         /*
 621          * If there was a memory error and we've overwritten all the
 622          * mapped blocks then we can now return that memory error
 623          */
 624         ret = dio->page_errors;
 625         if (ret == 0) {
 626                 BUG_ON(sdio->block_in_file >= sdio->final_block_in_request);
 627                 fs_startblk = sdio->block_in_file >> sdio->blkfactor;
 628                 fs_endblk = (sdio->final_block_in_request - 1) >>
 629                                         sdio->blkfactor;
 630                 fs_count = fs_endblk - fs_startblk + 1;
 631
 632                 map_bh->b_state = 0;
 633                 map_bh->b_size = fs_count << i_blkbits;
 634
 635                 /*
 636                  * For writes that could fill holes inside i_size on a
 637                  * DIO_SKIP_HOLES filesystem we forbid block creations: only
 638                  * overwrites are permitted. We will return early to the caller
 639                  * once we see an unmapped buffer head returned, and the caller
 640                  * will fall back to buffered I/O.
 641                  *
 642                  * Otherwise the decision is left to the get_blocks method,
 643                  * which may decide to handle it or also return an unmapped
 644                  * buffer head.
 645                  */
 646                 create = dio->op == REQ_OP_WRITE;
 647                 if (dio->flags & DIO_SKIP_HOLES) {
 648                         if (fs_startblk <= ((i_size_read(dio->inode) - 1) >>
 649                                                         i_blkbits))
 650                                 create = 0;
 651                 }
 652
 653                 ret = (*sdio->get_block)(dio->inode, fs_startblk,
 654                                                 map_bh, create);
 655
 656                 /* Store for completion */
 657                 dio->private = map_bh->b_private;
 658
 659                 if (ret == 0 && buffer_defer_completion(map_bh))
 660                         ret = dio_set_defer_completion(dio);
 661         }
 662         return ret;
 663 }
 664
```

## Overview

## Analysis
#### parameters 
