## Code
```c
/* fs/direct-io.c */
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
