## Code
```c
/* block/blk-core.c */
1950 /**
1951  * generic_make_request - hand a buffer to its device driver for I/O
1952  * @bio:  The bio describing the location in memory and on the device.
1953  *
1954  * generic_make_request() is used to make I/O requests of block
1955  * devices. It is passed a &struct bio, which describes the I/O that needs
1956  * to be done.
1957  *
1958  * generic_make_request() does not return any status.  The
1959  * success/failure status of the request, along with notification of
1960  * completion, is delivered asynchronously through the bio->bi_end_io
1961  * function described (one day) else where.
1962  *
1963  * The caller of generic_make_request must make sure that bi_io_vec
1964  * are set to describe the memory buffer, and that bi_dev and bi_sector are
1965  * set to describe the device address, and the
1966  * bi_end_io and optionally bi_private are set to describe how
1967  * completion notification should be signaled.
1968  *
1969  * generic_make_request and the drivers it calls may use bi_next if this
1970  * bio happens to be merged with someone else, and may resubmit the bio to
1971  * a lower device by calling into generic_make_request recursively, which
1972  * means the bio should NOT be touched after the call to ->make_request_fn.
1973  */
1974 blk_qc_t generic_make_request(struct bio *bio)
1975 {
1976         /*
1977          * bio_list_on_stack[0] contains bios submitted by the current
1978          * make_request_fn.
1979          * bio_list_on_stack[1] contains bios that were submitted before
1980          * the current make_request_fn, but that haven't been processed
1981          * yet.
1982          */
1983         struct bio_list bio_list_on_stack[2];
1984         blk_qc_t ret = BLK_QC_T_NONE;
1985
1986         if (!generic_make_request_checks(bio))
1987                 goto out;
1988
1989         /*
1990          * We only want one ->make_request_fn to be active at a time, else
1991          * stack usage with stacked devices could be a problem.  So use
1992          * current->bio_list to keep a list of requests submited by a
1993          * make_request_fn function.  current->bio_list is also used as a
1994          * flag to say if generic_make_request is currently active in this
1995          * task or not.  If it is NULL, then no make_request is active.  If
1996          * it is non-NULL, then a make_request is active, and new requests
1997          * should be added at the tail
1998          */
1999         if (current->bio_list) {
2000                 bio_list_add(&current->bio_list[0], bio);
2001                 goto out;
2002         }
2003
2004         /* following loop may be a bit non-obvious, and so deserves some
2005          * explanation.
2006          * Before entering the loop, bio->bi_next is NULL (as all callers
2007          * ensure that) so we have a list with a single bio.
2008          * We pretend that we have just taken it off a longer list, so
2009          * we assign bio_list to a pointer to the bio_list_on_stack,
2010          * thus initialising the bio_list of new bios to be
2011          * added.  ->make_request() may indeed add some more bios
2012          * through a recursive call to generic_make_request.  If it
2013          * did, we find a non-NULL value in bio_list and re-enter the loop
2014          * from the top.  In this case we really did just take the bio
2015          * of the top of the list (no pretending) and so remove it from
2016          * bio_list, and call into ->make_request() again.
2017          */
2018         BUG_ON(bio->bi_next);
2019         bio_list_init(&bio_list_on_stack[0]);
2020         current->bio_list = bio_list_on_stack;
2021         do {
2022                 struct request_queue *q = bdev_get_queue(bio->bi_bdev);
2023
2024                 if (likely(blk_queue_enter(q, false) == 0)) {
2025                         struct bio_list lower, same;
2026
2027                         /* Create a fresh bio_list for all subordinate requests */
2028                         bio_list_on_stack[1] = bio_list_on_stack[0];
2029                         bio_list_init(&bio_list_on_stack[0]);
2030                         ret = q->make_request_fn(q, bio);
2031
2032                         blk_queue_exit(q);
2033
2034                         /* sort new bios into those for a lower level
2035                          * and those for the same level
2036                          */
2037                         bio_list_init(&lower);
2038                         bio_list_init(&same);
2039                         while ((bio = bio_list_pop(&bio_list_on_stack[0])) != NULL)
2040                                 if (q == bdev_get_queue(bio->bi_bdev))
2041                                         bio_list_add(&same, bio);
2042                                 else
2043                                         bio_list_add(&lower, bio);
2044                         /* now assemble so we handle the lowest level first */
2045                         bio_list_merge(&bio_list_on_stack[0], &lower);
2046                         bio_list_merge(&bio_list_on_stack[0], &same);
2047                         bio_list_merge(&bio_list_on_stack[0], &bio_list_on_stack[1]);
2048                 } else {
2049                         bio_io_error(bio);
2050                 }
2051                 bio = bio_list_pop(&bio_list_on_stack[0]);
2052         } while (bio);
2053         current->bio_list = NULL; /* deactivate */
2054
2055 out:
2056         return ret;
2057 }
2058 EXPORT_SYMBOL(generic_make_request);
```

## Overview
* 상위 계층의 요청인 [[bio|struct bio]]를 병합 및 재배치하고 q->make_request_fn 함수를 통해 request 구조체의 할당 및 큐잉을 함

## Analysis
```c
1976         /*
1977          * bio_list_on_stack[0] contains bios submitted by the current
1978          * make_request_fn.
1979          * bio_list_on_stack[1] contains bios that were submitted before
1980          * the current make_request_fn, but that haven't been processed
1981          * yet.
1982          */
1983         struct bio_list bio_list_on_stack[2];
```
* I/O 스케줄링을 위한 bio_list 공간을 확보함
  * bio_list_on_stack[0]: 현재 제출된 bio 리스트
  * bio_list_on_stack[1]: 과거에 제출되었지만 아직 처리되지 못한 bio 리스트

```c
1989         /*
1990          * We only want one ->make_request_fn to be active at a time, else
1991          * stack usage with stacked devices could be a problem.  So use
1992          * current->bio_list to keep a list of requests submited by a
1993          * make_request_fn function.  current->bio_list is also used as a
1994          * flag to say if generic_make_request is currently active in this
1995          * task or not.  If it is NULL, then no make_request is active.  If
1996          * it is non-NULL, then a make_request is active, and new requests
1997          * should be added at the tail
1998          */
1999         if (current->bio_list) {
2000                 bio_list_add(&current->bio_list[0], bio);
2001                 goto out;
2002         }
```
current->bio_list 가 null이 아니면 generic_make_request가 재귀적으로 호출된 경우이므로 bio_list_on_stack[0]: 현재 제출된 bio 리스트에 bio를 추가하고 끝냄. 여러 장치를 하나의 장치처럼 쓰는 등 몇몇 특수한 경우에 재귀적으로 호출됨. 여기서부터 다시 정리

```c
2004         /* following loop may be a bit non-obvious, and so deserves some
2005          * explanation.
2006          * Before entering the loop, bio->bi_next is NULL (as all callers
2007          * ensure that) so we have a list with a single bio.
2008          * We pretend that we have just taken it off a longer list, so
2009          * we assign bio_list to a pointer to the bio_list_on_stack,
2010          * thus initialising the bio_list of new bios to be
2011          * added.  ->make_request() may indeed add some more bios
2012          * through a recursive call to generic_make_request.  If it
2013          * did, we find a non-NULL value in bio_list and re-enter the loop
2014          * from the top.  In this case we really did just take the bio
2015          * of the top of the list (no pretending) and so remove it from
2016          * bio_list, and call into ->make_request() again.
2017          */
2018         BUG_ON(bio->bi_next);
2019         bio_list_init(&bio_list_on_stack[0]);
2020         current->bio_list = bio_list_on_stack;
```
* bio_list_on_stack을 초기화하고 현재 task_struct의 bio_list에 그 주소값을 저장함

```c
2021         do {
2022                 struct request_queue *q = bdev_get_queue(bio->bi_bdev);
2023
2024                 if (likely(blk_queue_enter(q, false) == 0)) {
2025                         struct bio_list lower, same;
2026
2027                         /* Create a fresh bio_list for all subordinate requests */
2028                         bio_list_on_stack[1] = bio_list_on_stack[0];
2029                         bio_list_init(&bio_list_on_stack[0]);
2030                         ret = q->make_request_fn(q, bio);
2031
2032                         blk_queue_exit(q);
2033
2034                         /* sort new bios into those for a lower level
2035                          * and those for the same level
2036                          */
2037                         bio_list_init(&lower);
2038                         bio_list_init(&same);
2039                         while ((bio = bio_list_pop(&bio_list_on_stack[0])) != NULL)
2040                                 if (q == bdev_get_queue(bio->bi_bdev))
2041                                         bio_list_add(&same, bio);
2042                                 else
2043                                         bio_list_add(&lower, bio);
2044                         /* now assemble so we handle the lowest level first */
2045                         bio_list_merge(&bio_list_on_stack[0], &lower);
2046                         bio_list_merge(&bio_list_on_stack[0], &same);
2047                         bio_list_merge(&bio_list_on_stack[0], &bio_list_on_stack[1]);
2048                 } else {
2049                         bio_io_error(bio);
2050                 }
2051                 bio = bio_list_pop(&bio_list_on_stack[0]);
2052         } while (bio);
```
* bio가 NULL이 아니면 반복 수행함
* q->make_request_fn 함수를 호출하면, block/blk-md.c에 있는 blk_mq_make_request(멀티큐)나 blk_sq_make_request(싱글큐)가 실제로 호출됨. 이 함수들 안에서 elevator 처리 및 request 구조체의 할당과 큐잉을 함
  * 실제 요청의 처리는 q->request_fn 함수를 통해 처리됨. 예를들어 SATA 계열 드라이버의 경우 q->request_fn 함수는 drivers/block/sx8.c 파일의 carm_rq_fn 임. 드라이버는 carm_rq_fn 함수를 이용해 request_queue 구조체로부터 request 구조체를 가져와서 처리함

## Parameters