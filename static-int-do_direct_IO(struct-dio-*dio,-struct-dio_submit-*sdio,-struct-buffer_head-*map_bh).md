

(( 타카하시 책 ))
do_holes: 페이지 내에 비어 있는 부분 = hole
비어 있는 페이지 hole을? 0으로 채운다
--> zero_user : 한 block을  zeroing함

비어있는 부분
 == 데이터 블록이 없는 경우
 == (file) hole

HOLE을 처리하는 것은
1) buffer cache가 mapping되지 않은 경우 ( line 979 )
== file hole 인 경우
--> 페이지 내에 해당하는 부분을 0으로 초기화


2) buffer cache가 mapping되고,
하나의 블록이 더 작은 단위로 나뉘지 않고 (blkfactor == 0)
== blkfactor가 0이면, user의 요청이 file system의 block size와 align이 맞는 경우


3) else ( buffer cache map 완료, blkfactor != 0 )

 i) file system block 의 일부에만 write하는 경우, 사용되지 않는 나머지 부분을 zeroing함
...




















```c
/* fs/direct-io.c */
 889 /*
 890  * Walk the user pages, and the file, mapping blocks to disk and generating
 891  * a sequence of (page,offset,len,block) mappings.  These mappings are injected
 892  * into submit_page_section(), which takes care of the next stage of submission
 893  *
 894  * Direct IO against a blockdev is different from a file.  Because we can
 895  * happily perform page-sized but 512-byte aligned IOs.  It is important that
 896  * blockdev IO be able to have fine alignment and large sizes.
 897  *
 898  * So what we do is to permit the ->get_block function to populate bh.b_size
 899  * with the size of IO which is permitted at this offset and this i_blkbits.
 900  *
 901  * For best results, the blockdev should be set up with 512-byte i_blkbits and
 902  * it should set b_size to PAGE_SIZE or more inside get_block().  This gives
 903  * fine alignment but still allows this function to work in PAGE_SIZE units.
 904  */
 905 static int do_direct_IO(struct dio *dio, struct dio_submit *sdio,
 906                         struct buffer_head *map_bh)
 907 {
 908         const unsigned blkbits = sdio->blkbits;
 909         const unsigned i_blkbits = blkbits + sdio->blkfactor;
 910         int ret = 0;
 912         while (sdio->block_in_file < sdio->final_block_in_request) {
 913                 struct page *page;
 914                 size_t from, to;
 915
 916                 page = dio_get_page(dio, sdio);
 917                 if (IS_ERR(page)) {
 918                         ret = PTR_ERR(page);
 919                         goto out;
 920                 }
 921                 from = sdio->head ? 0 : sdio->from;
 922                 to = (sdio->head == sdio->tail - 1) ? sdio->to : PAGE_SIZE;
 923                 sdio->head++;
 924
 925                 while (from < to) {
 926                         unsigned this_chunk_bytes;      /* # of bytes mapped */
 927                         unsigned this_chunk_blocks;     /* # of blocks */
 928                         unsigned u;
 929
 930                         if (sdio->blocks_available == 0) {
 931                                 /*
 932                                  * Need to go and map some more disk
 933                                  */
 934                                 unsigned long blkmask;
 935                                 unsigned long dio_remainder;
 936
 937                                 ret = get_more_blocks(dio, sdio, map_bh);
 938                                 if (ret) {
 939                                         put_page(page);
 940                                         goto out;
 941                                 }
 942                                 if (!buffer_mapped(map_bh))
 943                                         goto do_holes;
 944
 945                                 sdio->blocks_available =
 946                                                 map_bh->b_size >> blkbits;
 947                                 sdio->next_block_for_io =
 948                                         map_bh->b_blocknr << sdio->blkfactor;
 949                                 if (buffer_new(map_bh)) {
 950                                         clean_bdev_aliases(
 951                                                 map_bh->b_bdev,
 952                                                 map_bh->b_blocknr,
 953                                                 map_bh->b_size >> i_blkbits);
 954                                 }
 955
 956                                 if (!sdio->blkfactor)
 957                                         goto do_holes;
 958
 959                                 blkmask = (1 << sdio->blkfactor) - 1;
 960                                 dio_remainder = (sdio->block_in_file & blkmask);
 961
 962                                 /*
 963                                  * If we are at the start of IO and that IO
 964                                  * starts partway into a fs-block,
 965                                  * dio_remainder will be non-zero.  If the IO
 966                                  * is a read then we can simply advance the IO
 967                                  * cursor to the first block which is to be
 968                                  * read.  But if the IO is a write and the
 969                                  * block was newly allocated we cannot do that;
 970                                  * the start of the fs block must be zeroed out
 971                                  * on-disk
 972                                  */
 973                                 if (!buffer_new(map_bh))
 974                                         sdio->next_block_for_io += dio_remainder;
 975                                 sdio->blocks_available -= dio_remainder;
 976                         }
 977 do_holes:
 978                         /* Handle holes */
 979                         if (!buffer_mapped(map_bh)) {
 980                                 loff_t i_size_aligned;
 981
 982                                 /* AKPM: eargh, -ENOTBLK is a hack */
 983                                 if (dio->op == REQ_OP_WRITE) {
 984                                         put_page(page);
 985                                         return -ENOTBLK;
 986                                 }
 987
 988                                 /*
 989                                  * Be sure to account for a partial block as the
 990                                  * last block in the file
 991                                  */
 992                                 i_size_aligned = ALIGN(i_size_read(dio->inode),
 993                                                         1 << blkbits);
 994                                 if (sdio->block_in_file >=
 995                                                 i_size_aligned >> blkbits) {
 996                                         /* We hit eof */
 997                                         put_page(page);
 998                                         goto out;
 999                                 }
1000                                 zero_user(page, from, 1 << blkbits);
1001                                 sdio->block_in_file++;
1002                                 from += 1 << blkbits;
1003                                 dio->result += 1 << blkbits;
1004                                 goto next_block;
1005                         }
1006
1007                         /*
1008                          * If we're performing IO which has an alignment which
1009                          * is finer than the underlying fs, go check to see if
1010                          * we must zero out the start of this block.
1011                          */
1012                         if (unlikely(sdio->blkfactor && !sdio->start_zero_done))
1013                                 dio_zero_block(dio, sdio, 0, map_bh);
1014
1015                         /*
1016                          * Work out, in this_chunk_blocks, how much disk we
1017                          * can add to this page
1018                          */
1019                         this_chunk_blocks = sdio->blocks_available;
1020                         u = (to - from) >> blkbits;
1021                         if (this_chunk_blocks > u)
1022                                 this_chunk_blocks = u;
1023                         u = sdio->final_block_in_request - sdio->block_in_file;
1024                         if (this_chunk_blocks > u)
1025                                 this_chunk_blocks = u;
1026                         this_chunk_bytes = this_chunk_blocks << blkbits;
1027                         BUG_ON(this_chunk_bytes == 0);
1028
1029                         if (this_chunk_blocks == sdio->blocks_available)
1030                                 sdio->boundary = buffer_boundary(map_bh);
1031                         ret = submit_page_section(dio, sdio, page,
1032                                                   from,
1033                                                   this_chunk_bytes,
1034                                                   sdio->next_block_for_io,
1035                                                   map_bh);
1036                         if (ret) {
1037                                 put_page(page);
1038                                 goto out;
1039                         }
1040                         sdio->next_block_for_io += this_chunk_blocks;
1041
1042                         sdio->block_in_file += this_chunk_blocks;
1043                         from += this_chunk_bytes;
1044                         dio->result += this_chunk_bytes;
1045                         sdio->blocks_available -= this_chunk_blocks;
1046 next_block:
1047                         BUG_ON(sdio->block_in_file > sdio->final_block_in_request);
1048                         if (sdio->block_in_file == sdio->final_block_in_request)
1049                                 break;
1050                 }
1051
1052                 /* Drop the ref which was taken in get_user_pages() */
1053                 put_page(page);
1054         }
1055 out:
1056         return ret;
1057 }
```

## Overview
bio 구조체는 IO를 수행할 디바이스의 블록 정보와 데이터를 메모리에 저장하기 위한 메모리 영역의 정보를 포함. bio는 블록장치의 물리적으로 연속된 영역을 단위로 생성됨. 이 함수는 bio 구조체의 정보를 채워넣고 발행하는 함수임. 프로세스 공간의 페이지를 1개씩 처리하며 이것이 제일 큰 루프가 됨. 이 루프 안에서 get_blocks 함수를 호출하여 장치의 블록 번호를 구하고 블록이 연속된 구간을 1개의 bio 구조체로 만듬

## Analysis
```c
 908         const unsigned blkbits = sdio->blkbits;
 909         const unsigned i_blkbits = blkbits + sdio->blkfactor;
 910         int ret = 0;
 912         while (sdio->block_in_file < sdio->final_block_in_request) {
 913                 struct page *page;
 914                 size_t from, to;
 915
 916                 page = dio_get_page(dio, sdio);
 917                 if (IS_ERR(page)) {
 918                         ret = PTR_ERR(page);
 919                         goto out;
 920                 }
 921                 from = sdio->head ? 0 : sdio->from;
 922                 to = (sdio->head == sdio->tail - 1) ? sdio->to : PAGE_SIZE;
 923                 sdio->head++;
 924
 925                 while (from < to) {
 ...                 ...
1050                 }
1051
1052                 /* Drop the ref which was taken in get_user_pages() */
1053                 put_page(page);
1054         }
1055 out:
1056         return ret;
1057 }
```
* 요청한 마지막 블록을 읽을 때까지 반복 수행함
  * dio_get_page를 통해 user buffer에 해당하는 페이지를 가져옴
  * dio_submit의 page queue에는 user 영역의 버퍼에 해당하는 페이지가 순서대로 존재함
    * 현재 처리하고자 하는 페이지가 첫번째 페이지면 시작 offset(sdio->from)부터 작업을 수행하고, 마지막 페이지면 종료 offset(sdio->to)까지 작업을 진행함
  * 현재 처리하고자 하는 페이지의 from부터 to까지 IO를 수행함
  * IO가 끝난 페이지의 참조 카운트를 낮춤

```c
 925                 while (from < to) {
 926                         unsigned this_chunk_bytes;      /* # of bytes mapped */
 927                         unsigned this_chunk_blocks;     /* # of blocks */
 928                         unsigned u;
 929
 930                         if (sdio->blocks_available == 0) {
 931                                 /*
 932                                  * Need to go and map some more disk
 933                                  */
 934                                 unsigned long blkmask;
 935                                 unsigned long dio_remainder;
 936
 937                                 ret = get_more_blocks(dio, sdio, map_bh);
 938                                 if (ret) {
 939                                         put_page(page);
 940                                         goto out;
 941                                 }
 942                                 if (!buffer_mapped(map_bh))
 943                                         goto do_holes;
 944
 945                                 sdio->blocks_available =
 946                                                 map_bh->b_size >> blkbits;
 947                                 sdio->next_block_for_io =
 948                                         map_bh->b_blocknr << sdio->blkfactor;
 949                                 if (buffer_new(map_bh)) {
 950                                         clean_bdev_aliases(
 951                                                 map_bh->b_bdev,
 952                                                 map_bh->b_blocknr,
 953                                                 map_bh->b_size >> i_blkbits);
 954                                 }
 955
 956                                 if (!sdio->blkfactor)
 957                                         goto do_holes;
 958
 959                                 blkmask = (1 << sdio->blkfactor) - 1;
 960                                 dio_remainder = (sdio->block_in_file & blkmask);
 961
 962                                 /*
 963                                  * If we are at the start of IO and that IO
 964                                  * starts partway into a fs-block,
 965                                  * dio_remainder will be non-zero.  If the IO
 966                                  * is a read then we can simply advance the IO
 967                                  * cursor to the first block which is to be
 968                                  * read.  But if the IO is a write and the
 969                                  * block was newly allocated we cannot do that;
 970                                  * the start of the fs block must be zeroed out
 971                                  * on-disk
 972                                  */
 973                                 if (!buffer_new(map_bh))
 974                                         sdio->next_block_for_io += dio_remainder;
 975                                 sdio->blocks_available -= dio_remainder;
 976                         }
```
* 👍 USER 영역 버퍼와 disk의 physical block의 순서를 mapping
* 👍 blocks_available은 도대체 무엇인가
* buffer_head가 mapped 상태가 되려면, 아래 3 가지 정보를 가져야함
  * 블록 장치 정보 (b_bdev)
  * 블록 번호 (b_blocknr)
  * 블록 크기 (b_size)
* buffer_mapped 매크로는 buffer_head의 상태가 mapped인지 확인함
* get_more_blocks 함수를 통해 블록 번호 등을 요청하고, buffer_head 구조체에 정보를 저장함
* file hole은 file offset 상 존재하나, 실제 디스크에 저장되지는 않은 공간임
  * 예를 들어, file offset을 file 끝 너머로 옮기고 쓰기 작업을 하는 경우 file hole이 생김


* [[submit_page_section|static inline int submit_page_section(struct dio *dio, struct dio_submit *sdio, struct page *page, unsigned offset, unsigned len, sector_t blocknr, struct buffer_head *map_bh)]]

## Parameters