## Code
```c
/* fs/direct-io.c */
 772 /*
 773  * An autonomous function to put a chunk of a page under deferred IO.
 774  *
 775  * The caller doesn't actually know (or care) whether this piece of page is in
 776  * a BIO, or is under IO or whatever.  We just take care of all possible
 777  * situations here.  The separation between the logic of do_direct_IO() and
 778  * that of submit_page_section() is important for clarity.  Please don't break.
 779  *
 780  * The chunk of page starts on-disk at blocknr.
 781  *
 782  * We perform deferred IO, by recording the last-submitted page inside our
 783  * private part of the dio structure.  If possible, we just expand the IO
 784  * across that page here.
 785  *
 786  * If that doesn't work out then we put the old page into the bio and add this
 787  * page to the dio instead.
 788  */
 789 static inline int
 790 submit_page_section(struct dio *dio, struct dio_submit *sdio, struct page *page,
 791                     unsigned offset, unsigned len, sector_t blocknr,
 792                     struct buffer_head *map_bh)
 793 {
 794         int ret = 0;
 795
 796         if (dio->op == REQ_OP_WRITE) {
 797                 /*
 798                  * Read accounting is performed in submit_bio()
 799                  */
 800                 task_io_account_write(len);
 801         }
 802
 803         /*
 804          * Can we just grow the current page's presence in the dio?
 805          */
 806         if (sdio->cur_page == page &&
 807             sdio->cur_page_offset + sdio->cur_page_len == offset &&
 808             sdio->cur_page_block +
 809             (sdio->cur_page_len >> sdio->blkbits) == blocknr) {
 810                 sdio->cur_page_len += len;
 811                 goto out;
 812         }
 813
 814         /*
 815          * If there's a deferred page already there then send it.
 816          */
 817         if (sdio->cur_page) {
 818                 ret = dio_send_cur_page(dio, sdio, map_bh);
 819                 put_page(sdio->cur_page);
 820                 sdio->cur_page = NULL;
 821                 if (ret)
 822                         return ret;
 823         }
 824
 825         get_page(page);         /* It is in dio */
 826         sdio->cur_page = page;
 827         sdio->cur_page_offset = offset;
 828         sdio->cur_page_len = len;
 829         sdio->cur_page_block = blocknr;
 830         sdio->cur_page_fs_offset = sdio->block_in_file << sdio->blkbits;
 831 out:
 832         /*
 833          * If sdio->boundary then we want to schedule the IO now to
 834          * avoid metadata seeks.
 835          */
 836         if (sdio->boundary) {
 837                 ret = dio_send_cur_page(dio, sdio, map_bh);
 838                 dio_bio_submit(dio, sdio);
 839                 put_page(sdio->cur_page);
 840                 sdio->cur_page = NULL;
 841         }
 842         return ret;
 843 }
```

## Overview
[[dio_send_cur_page|static inline int dio_send_cur_page(struct dio *dio, struct dio_submit *sdio, struct buffer_head *map_bh)]]
[[dio_bio_submit|static inline void dio_bio_submit(struct dio *dio, struct dio_submit *sdio)]]

## Analysis


## Parameters