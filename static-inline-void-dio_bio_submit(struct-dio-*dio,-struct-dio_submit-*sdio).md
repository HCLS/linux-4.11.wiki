## Code
```c
/* fs/direct-io.c */
 393 /*
 394  * In the AIO read case we speculatively dirty the pages before starting IO.
 395  * During IO completion, any of these pages which happen to have been written
 396  * back will be redirtied by bio_check_pages_dirty().
 397  *
 398  * bios hold a dio reference between submit_bio and ->end_io.
 399  */
 400 static inline void dio_bio_submit(struct dio *dio, struct dio_submit *sdio)
 401 {
 402         struct bio *bio = sdio->bio;
 403         unsigned long flags;
 404
 405         bio->bi_private = dio;
 406
 407         spin_lock_irqsave(&dio->bio_lock, flags);
 408         dio->refcount++;
 409         spin_unlock_irqrestore(&dio->bio_lock, flags);
 410
 411         if (dio->is_async && dio->op == REQ_OP_READ && dio->should_dirty)
 412                 bio_set_pages_dirty(bio);
 413
 414         dio->bio_bdev = bio->bi_bdev;
 415
 416         if (sdio->submit_io) {
 417                 sdio->submit_io(bio, dio->inode, sdio->logical_offset_in_bio);
 418                 dio->bio_cookie = BLK_QC_T_NONE;
 419         } else
 420                 dio->bio_cookie = submit_bio(bio);
 421
 422         sdio->bio = NULL;
 423         sdio->boundary = 0;
 424         sdio->logical_offset_in_bio = 0;
 425 }
```

## Overview
[[submit_bio|blk_qc_t submit_bio(struct bio *bio)]]

## Analysis


## Parameters