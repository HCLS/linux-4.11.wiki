## Code
```c
  47 /*
  48  * This code generally works in units of "dio_blocks".  A dio_block is
  49  * somewhere between the hard sector size and the filesystem block size.  it
  50  * is determined on a per-invocation basis.   When talking to the filesystem
  51  * we need to convert dio_blocks to fs_blocks by scaling the dio_block quantity
  52  * down by dio->blkfactor.  Similarly, fs-blocksize quantities are converted
  53  * to bio_block quantities by shifting left by blkfactor.
  54  *
  55  * If blkfactor is zero then the user's request was aligned to the filesystem's
  56  * blocksize.
  57  */
  58
  59 /* dio_state only used in the submission path */
  60
  61 struct dio_submit {
  62         struct bio *bio;                /* bio under assembly */
  63         unsigned blkbits;               /* doesn't change */
  64         unsigned blkfactor;             /* When we're using an alignment which
  65                                            is finer than the filesystem's soft
  66                                            blocksize, this specifies how much
  67                                            finer.  blkfactor=2 means 1/4-block
  68                                            alignment.  Does not change */
  69         unsigned start_zero_done;       /* flag: sub-blocksize zeroing has
  70                                            been performed at the start of a
  71                                            write */
  72         int pages_in_io;                /* approximate total IO pages */
  73         sector_t block_in_file;         /* Current offset into the underlying
  74                                            file in dio_block units. */
  75         unsigned blocks_available;      /* At block_in_file.  changes */
  76         int reap_counter;               /* rate limit reaping */
  77         sector_t final_block_in_request;/* doesn't change */
  78         int boundary;                   /* prev block is at a boundary */
  79         get_block_t *get_block;         /* block mapping function */
  80         dio_submit_t *submit_io;        /* IO submition function */
  81
  82         loff_t logical_offset_in_bio;   /* current first logical block in bio */
  83         sector_t final_block_in_bio;    /* current final block in bio + 1 */
  84         sector_t next_block_for_io;     /* next block to be put under IO,
  85                                            in dio_blocks units */
  86
  87         /*
  88          * Deferred addition of a page to the dio.  These variables are
  89          * private to dio_send_cur_page(), submit_page_section() and
  90          * dio_bio_add_page().
  91          */
  92         struct page *cur_page;          /* The page */
  93         unsigned cur_page_offset;       /* Offset into it, in bytes */
  94         unsigned cur_page_len;          /* Nr of bytes at cur_page_offset */
  95         sector_t cur_page_block;        /* Where it starts */
  96         loff_t cur_page_fs_offset;      /* Offset in file */
  97
  98         struct iov_iter *iter;
  99         /*
 100          * Page queue.  These variables belong to dio_refill_pages() and
 101          * dio_get_page().
 102          */
 103         unsigned head;                  /* next page to process */
 104         unsigned tail;                  /* last valid page + 1 */
 105         size_t from, to;
 106 };
```

## Overview

## Analysis

#### Members 

* .

