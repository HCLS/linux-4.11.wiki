## Code
```c
/* fs/direct-io.c */
 715 /*
 716  * Put cur_page under IO.  The section of cur_page which is described by
 717  * cur_page_offset,cur_page_len is put into a BIO.  The section of cur_page
 718  * starts on-disk at cur_page_block.
 719  *
 720  * We take a ref against the page here (on behalf of its presence in the bio).
 721  *
 722  * The caller of this function is responsible for removing cur_page from the
 723  * dio, and for dropping the refcount which came from that presence.
 724  */
 725 static inline int dio_send_cur_page(struct dio *dio, struct dio_submit *sdio,
 726                 struct buffer_head *map_bh)
 727 {
 728         int ret = 0;
 729
 730         if (sdio->bio) {
 731                 loff_t cur_offset = sdio->cur_page_fs_offset;
 732                 loff_t bio_next_offset = sdio->logical_offset_in_bio +
 733                         sdio->bio->bi_iter.bi_size;
 734
 735                 /*
 736                  * See whether this new request is contiguous with the old.
 737                  *
 738                  * Btrfs cannot handle having logically non-contiguous requests
 739                  * submitted.  For example if you have
 740                  *
 741                  * Logical:  [0-4095][HOLE][8192-12287]
 742                  * Physical: [0-4095]      [4096-8191]
 743                  *
 744                  * We cannot submit those pages together as one BIO.  So if our
 745                  * current logical offset in the file does not equal what would
 746                  * be the next logical offset in the bio, submit the bio we
 747                  * have.
 748                  */
 749                 if (sdio->final_block_in_bio != sdio->cur_page_block ||
 750                     cur_offset != bio_next_offset)
 751                         dio_bio_submit(dio, sdio);
 752         }
 753
 754         if (sdio->bio == NULL) {
 755                 ret = dio_new_bio(dio, sdio, sdio->cur_page_block, map_bh);
 756                 if (ret)
 757                         goto out;
 758         }
 759
 760         if (dio_bio_add_page(sdio) != 0) {
 761                 dio_bio_submit(dio, sdio);
 762                 ret = dio_new_bio(dio, sdio, sdio->cur_page_block, map_bh);
 763                 if (ret == 0) {
 764                         ret = dio_bio_add_page(sdio);
 765                         BUG_ON(ret != 0);
 766                 }
 767         }
 768 out:
 769         return ret;
 770 }
```

## Overview

## Analysis


## Parameters