## Code
```c
/* include/linux/blk_types.h */
 20 /*
 21  * main unit of I/O for the block layer and lower layers (ie drivers and
 22  * stacking drivers)
 23  */
 24 struct bio {
 25         struct bio              *bi_next;       /* request queue link */
 26         struct block_device     *bi_bdev;
 27         int                     bi_error;
 28         unsigned int            bi_opf;         /* bottom bits req flags,
 29                                                  * top bits REQ_OP. Use
 30                                                  * accessors.
 31                                                  */
 32         unsigned short          bi_flags;       /* status, command, etc */
 33         unsigned short          bi_ioprio;
 34
 35         struct bvec_iter        bi_iter;
 36
 37         /* Number of segments in this BIO after
 38          * physical address coalescing is performed.
 39          */
 40         unsigned int            bi_phys_segments;
 41
 42         /*
 43          * To keep track of the max segment size, we account for the
 44          * sizes of the first and last mergeable segments in this bio.
 45          */
 46         unsigned int            bi_seg_front_size;
 47         unsigned int            bi_seg_back_size;
 48
 49         atomic_t                __bi_remaining;
 50
 51         bio_end_io_t            *bi_end_io;
 52
 53         void                    *bi_private;
 54 #ifdef CONFIG_BLK_CGROUP
 55         /*
 56          * Optional ioc and css associated with this bio.  Put on bio
 57          * release.  Read comment on top of bio_associate_current().
 58          */
 59         struct io_context       *bi_ioc;
 60         struct cgroup_subsys_state *bi_css;
 61 #endif
 62         union {
 63 #if defined(CONFIG_BLK_DEV_INTEGRITY)
 64                 struct bio_integrity_payload *bi_integrity; /* data integrity */
 65 #endif
 66         };
 67
 68         unsigned short          bi_vcnt;        /* how many bio_vec's */
 69
 70         /*
 71          * Everything starting with bi_max_vecs will be preserved by bio_reset()
 72          */
 73
 74         unsigned short          bi_max_vecs;    /* max bvl_vecs we can hold */
 75
 76         atomic_t                __bi_cnt;       /* pin count */
 77
 78         struct bio_vec          *bi_io_vec;     /* the actual vec list */
 79
 80         struct bio_set          *bi_pool;
 81
 82         /*
 83          * We can inline a number of vecs at the end of the bio, to avoid
 84          * double allocations for a small number of bio_vecs. This member
 85          * MUST obviously be kept at the very end of the bio.
 86          */
 87         struct bio_vec          bi_inline_vecs[0];
 88 };
```

## Overview
* 파일시스템과 블록 디바이스층의 인터페이스
* 단방향 연결 리스트로 bio list가 구성됨

## Analysis
* bi_bdev: 블록 장치
* bi_io_vec: bio_vec 리스트
* bi_vcnt: bio_vec 개수
* bi_end_io: 요청의 결과를 비동기적으로 전달하기 위한 콜백 함수 
* bi_next: request 구조체에서의 연결용 링크
