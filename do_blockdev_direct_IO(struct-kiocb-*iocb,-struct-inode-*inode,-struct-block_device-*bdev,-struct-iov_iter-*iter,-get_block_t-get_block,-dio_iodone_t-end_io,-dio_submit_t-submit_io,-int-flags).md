```c
/* /fs/direct-io.c */
1081 /*
1082  * This is a library function for use by filesystem drivers.
1083  *
1084  * The locking rules are governed by the flags parameter:
1085  *  - if the flags value contains DIO_LOCKING we use a fancy locking
1086  *    scheme for dumb filesystems.
1087  *    For writes this function is called under i_mutex and returns with
1088  *    i_mutex held, for reads, i_mutex is not held on entry, but it is
1089  *    taken and dropped again before returning.
1090  *  - if the flags value does NOT contain DIO_LOCKING we don't use any
1091  *    internal locking but rather rely on the filesystem to synchronize
1092  *    direct I/O reads/writes versus each other and truncate.
1093  *
1094  * To help with locking against truncate we incremented the i_dio_count
1095  * counter before starting direct I/O, and decrement it once we are done.
1096  * Truncate can wait for it to reach zero to provide exclusion.  It is
1097  * expected that filesystem provide exclusion between new direct I/O
1098  * and truncates.  For DIO_LOCKING filesystems this is done by i_mutex,
1099  * but other filesystems need to take care of this on their own.
1100  *
1101  * NOTE: if you pass "sdio" to anything by pointer make sure that function
1102  * is always inlined. Otherwise gcc is unable to split the structure into
1103  * individual fields and will generate much worse code. This is important
1104  * for the whole file.
1105  */
1106 static inline ssize_t
1107 do_blockdev_direct_IO(struct kiocb *iocb, struct inode *inode,
1108                       struct block_device *bdev, struct iov_iter *iter,
1109                       get_block_t get_block, dio_iodone_t end_io,
1110                       dio_submit_t submit_io, int flags)
1111 {
1112         unsigned i_blkbits = ACCESS_ONCE(inode->i_blkbits);
1113         unsigned blkbits = i_blkbits;
1114         unsigned blocksize_mask = (1 << blkbits) - 1;
1115         ssize_t retval = -EINVAL;
1116         size_t count = iov_iter_count(iter);
1117         loff_t offset = iocb->ki_pos;
1118         loff_t end = offset + count;
1119         struct dio *dio;
1120         struct dio_submit sdio = { 0, };
1121         struct buffer_head map_bh = { 0, };
1122         struct blk_plug plug;
1123         unsigned long align = offset | iov_iter_alignment(iter);
1124
1125         /*
1126          * Avoid references to bdev if not absolutely needed to give
1127          * the early prefetch in the caller enough time.
1128          */
1129
1130         if (align & blocksize_mask) {
1131                 if (bdev)
1132                         blkbits = blksize_bits(bdev_logical_block_size(bdev));
1133                 blocksize_mask = (1 << blkbits) - 1;
1134                 if (align & blocksize_mask)
1135                         goto out;
1136         }
1137
1138         /* watch out for a 0 len io from a tricksy fs */
1139         if (iov_iter_rw(iter) == READ && !iov_iter_count(iter))
1140                 return 0;
1141
1142         dio = kmem_cache_alloc(dio_cache, GFP_KERNEL);
1143         retval = -ENOMEM;
1144         if (!dio)
1145                 goto out;
1146         /*
1147          * Believe it or not, zeroing out the page array caused a .5%
1148          * performance regression in a database benchmark.  So, we take
1149          * care to only zero out what's needed.
1150          */
1151         memset(dio, 0, offsetof(struct dio, pages));
1152
1153         dio->flags = flags;
1154         if (dio->flags & DIO_LOCKING) {
1155                 if (iov_iter_rw(iter) == READ) {
1156                         struct address_space *mapping =
1157                                         iocb->ki_filp->f_mapping;
1158
1159                         /* will be released by direct_io_worker */
1160                         inode_lock(inode);
1161
1162                         retval = filemap_write_and_wait_range(mapping, offset,
1163                                                               end - 1);
1164                         if (retval) {
1165                                 inode_unlock(inode);
1166                                 kmem_cache_free(dio_cache, dio);
1167                                 goto out;
1168                         }
1169                 }
1170         }
1171
1172         /* Once we sampled i_size check for reads beyond EOF */
1173         dio->i_size = i_size_read(inode);
1174         if (iov_iter_rw(iter) == READ && offset >= dio->i_size) {
1175                 if (dio->flags & DIO_LOCKING)
1176                         inode_unlock(inode);
1177                 kmem_cache_free(dio_cache, dio);
1178                 retval = 0;
1179                 goto out;
1180         }
1181
1182         /*
1183          * For file extending writes updating i_size before data writeouts
1184          * complete can expose uninitialized blocks in dumb filesystems.
1185          * In that case we need to wait for I/O completion even if asked
1186          * for an asynchronous write.
1187          */
1188         if (is_sync_kiocb(iocb))
1189                 dio->is_async = false;
1190         else if (!(dio->flags & DIO_ASYNC_EXTEND) &&
1191                  iov_iter_rw(iter) == WRITE && end > i_size_read(inode))
1192                 dio->is_async = false;
1193         else
1194                 dio->is_async = true;
1195
1196         dio->inode = inode;
1197         if (iov_iter_rw(iter) == WRITE) {
1198                 dio->op = REQ_OP_WRITE;
1199                 dio->op_flags = REQ_SYNC | REQ_IDLE;
1200         } else {
1201                 dio->op = REQ_OP_READ;
1202         }
1203
1204         /*
1205          * For AIO O_(D)SYNC writes we need to defer completions to a workqueue
1206          * so that we can call ->fsync.
1207          */
1208         if (dio->is_async && iov_iter_rw(iter) == WRITE &&
1209             ((iocb->ki_filp->f_flags & O_DSYNC) ||
1210              IS_SYNC(iocb->ki_filp->f_mapping->host))) {
1211                 retval = dio_set_defer_completion(dio);
1212                 if (retval) {
1213                         /*
1214                          * We grab i_mutex only for reads so we don't have
1215                          * to release it here
1216                          */
1217                         kmem_cache_free(dio_cache, dio);
1218                         goto out;
1219                 }
1220         }
1221
1222         /*
1223          * Will be decremented at I/O completion time.
1224          */
1225         if (!(dio->flags & DIO_SKIP_DIO_COUNT))
1226                 inode_dio_begin(inode);
1227
1228         retval = 0;
1229         sdio.blkbits = blkbits;
1230         sdio.blkfactor = i_blkbits - blkbits;
1231         sdio.block_in_file = offset >> blkbits;
1232
1233         sdio.get_block = get_block;
1234         dio->end_io = end_io;
1235         sdio.submit_io = submit_io;
1236         sdio.final_block_in_bio = -1;
1237         sdio.next_block_for_io = -1;
1238
1239         dio->iocb = iocb;
1240
1241         spin_lock_init(&dio->bio_lock);
1242         dio->refcount = 1;
1243
1244         dio->should_dirty = (iter->type == ITER_IOVEC);
1245         sdio.iter = iter;
1246         sdio.final_block_in_request =
1247                 (offset + iov_iter_count(iter)) >> blkbits;
1248
1249         /*
1250          * In case of non-aligned buffers, we may need 2 more
1251          * pages since we need to zero out first and last block.
1252          */
1253         if (unlikely(sdio.blkfactor))
1254                 sdio.pages_in_io = 2;
1255
1256         sdio.pages_in_io += iov_iter_npages(iter, INT_MAX);
1257
1258         blk_start_plug(&plug);
1259
1260         retval = do_direct_IO(dio, &sdio, &map_bh);
1261         if (retval)
1262                 dio_cleanup(dio, &sdio);
1263
1264         if (retval == -ENOTBLK) {
1265                 /*
1266                  * The remaining part of the request will be
1267                  * be handled by buffered I/O when we return
1268                  */
1269                 retval = 0;
1270         }
1271         /*
1272          * There may be some unwritten disk at the end of a part-written
1273          * fs-block-sized block.  Go zero that now.
1274          */
1275         dio_zero_block(dio, &sdio, 1, &map_bh);
1276
1277         if (sdio.cur_page) {
1278                 ssize_t ret2;
1279
1280                 ret2 = dio_send_cur_page(dio, &sdio, &map_bh);
1281                 if (retval == 0)
1282                         retval = ret2;
1283                 put_page(sdio.cur_page);
1284                 sdio.cur_page = NULL;
1285         }
1286         if (sdio.bio)
1287                 dio_bio_submit(dio, &sdio);
1288
1289         blk_finish_plug(&plug);
1290
1291         /*
1292          * It is possible that, we return short IO due to end of file.
1293          * In that case, we need to release all the pages we got hold on.
1294          */
1295         dio_cleanup(dio, &sdio);
1296
1297         /*
1298          * All block lookups have been performed. For READ requests
1299          * we can let i_mutex go now that its achieved its purpose
1300          * of protecting us from looking up uninitialized blocks.
1301          */
1302         if (iov_iter_rw(iter) == READ && (dio->flags & DIO_LOCKING))
1303                 inode_unlock(dio->inode);
1304
1305         /*
1306          * The only time we want to leave bios in flight is when a successful
1307          * partial aio read or full aio write have been setup.  In that case
1308          * bio completion will call aio_complete.  The only time it's safe to
1309          * call aio_complete is when we return -EIOCBQUEUED, so we key on that.
1310          * This had *better* be the only place that raises -EIOCBQUEUED.
1311          */
1312         BUG_ON(retval == -EIOCBQUEUED);
1313         if (dio->is_async && retval == 0 && dio->result &&
1314             (iov_iter_rw(iter) == READ || dio->result == count))
1315                 retval = -EIOCBQUEUED;
1316         else
1317                 dio_await_completion(dio);
1318
1319         if (drop_refcount(dio) == 0) {
1320                 retval = dio_complete(dio, retval, false);
1321         } else
1322                 BUG_ON(retval != -EIOCBQUEUED);
1323
1324 out:
1325         return retval;
1326 }
```

## Overview
Direct IO의 핵심. 요청에 대한 정보를 dio, sdio 구조체에 채워넣어 작업용으로 사용함. dio, sdio 구조체를 인자로 [[do_direct_IO|static int do_direct_IO(struct dio *dio, struct dio_submit *sdio, struct buffer_head *map_bh)]] 함수를 호출하며 반환값에 따른 종료 처리까지 담당함. 일반적으로 bio 요청의 완료를 기다리지만, 부분적으로 비동기 읽기를 수행하거나 전체 비동기 쓰기를 수행하는 경우 bio 요청의 완료를 기다리지 않고 -EIOCBQUEUED를 반환함. 이 경우 bio 요청이 완료되며 aio_complete를 호출하여 비동기 IO에 관한 종료 처리를 함

* Caller의 초기 prefetching에 충분한 시간이 절대적으로 필요하지 않은 경우 bdev에 대한 참조를 피함
* 길이 0을 읽는 IO 요청은 0을 리턴함
* 읽기모드인 경우 i_size 값이 EOF를 넘는지 검사함
* 비동기 O_SYNC(파일의 데이터와 메타데이터가 저장장치에 기록되는것을 보장) 플래그로 오픈한 파일에 기록하는 경우 fsync를 수행을 위해 workqueue에서의 완료를 지연시킴
* inode의 i_dio_count는 I/O 완료시에 감소됨
* 정렬되지 않은 버퍼의 경우 첫 번째와 마지막 블록을 0으로 초기화해야하기 때문에 2개 이상의 page가 필요할 수도 있음
* fs-block-size의 일부만 쓰여진 경우 나머지 부분을 0으로 초기화 함
* EOF인 경우 short IO를 반환하고 가지고 있던 page를 release 함
* 모든 블록 조회가 수행됨. READ 요청의 경우 i_mutex를 초기화하여 초기화되지 않은 블록을 찾는 것을 방지 할 수 있음
* bio 완료를 기다리지 않아도 되는 유일한 경우는 부분 aio_read 혹은 전체 aio_write를 수행하는 경우임. 이 경우 bio 완료가 aio_complete역시 호출함. 유일하게 aio_complete를 안전하게 호출할 수 있는 때는 -EIOCBQUEUED가 반환되었을 경우임. 이 코드블록에서만 -EIOCBQUEUE가 반환될 수 있음

## Analysis

```c
1130         if (align & blocksize_mask) {
1131                 if (bdev)
1132                         blkbits = blksize_bits(bdev_logical_block_size(bdev));
1133                 blocksize_mask = (1 << blkbits) - 1;
1134                 if (align & blocksize_mask)
1135                         goto out;
1136         }
```
* align을 디바이스 블록 사이즈와 마스킹하여 정렬 여부 검사
* align: user 영역 버퍼 주소 + 읽기/쓰기할 데이터 크기 + 파일 오프셋
* 아래 항목 모두 디바이스 블록 단위로 정렬되어 있지 않으면, direct IO를 허용하지 않음
  * user 영역 버퍼의 주소
  * 읽기/쓰기할 데이터 크기
  * 파일 오프셋

```c
1142         dio = kmem_cache_alloc(dio_cache, GFP_KERNEL);
1143         retval = -ENOMEM;
1144         if (!dio)
1145                 goto out;
...          ...
1196         dio->inode = inode;
1197         if (iov_iter_rw(iter) == WRITE) {
1198                 dio->op = REQ_OP_WRITE;
1199                 dio->op_flags = REQ_SYNC | REQ_IDLE;
1200         } else {
1201                 dio->op = REQ_OP_READ;
1202         }
```
* dio 구조체를 할당받음
* dio (device IO) 구조체에 직접 전송 요청을 처리하기 위한 정보가 저장됨

```c
1204         /*
1205          * For AIO O_(D)SYNC writes we need to defer completions to a workqueue
1206          * so that we can call ->fsync.
1207          */
1208         if (dio->is_async && iov_iter_rw(iter) == WRITE &&
1209             ((iocb->ki_filp->f_flags & O_DSYNC) ||
1210              IS_SYNC(iocb->ki_filp->f_mapping->host))) {
1211                 retval = dio_set_defer_completion(dio);
1212                 if (retval) {
1213                         /*
1214                          * We grab i_mutex only for reads so we don't have
1215                          * to release it here
1216                          */
1217                         kmem_cache_free(dio_cache, dio);
1218                         goto out;
1219                 }
1220         }
```
* O_(D)SYNC 모드로 비동기 쓰기 IO를 수행하는 경우 dio_set_defer_completion(dio)을 호출하여 dio 컨텍스트에 defer_completion 플래그를 true로 설정함. 추후 dio_bio_end_aio 함수에서 완료 처리를 수행하는데 dio->defer_completion이 설정되어있는 경우 바로 dio_complete 함수를 호출하지 않고 슈퍼블록의 s_dio_done_wq 워크큐에 dio를 푸쉬하여 완료를 지연시킴. dio의 완료가 지연됨으로 인해 fsync를 호출할 수 있게 됨. 
  * O_DIRECT는 커널 페이지 캐시를 bypass하고, O_(D)SYNC를 설정하여 fsync를 호출하면 디스크 캐시의 내용까지 flush함

```c
1222         /*
1223          * Will be decremented at I/O completion time.
1224          */
1225         if (!(dio->flags & DIO_SKIP_DIO_COUNT))
1226                 inode_dio_begin(inode);
1227
1228         retval = 0;
1229         sdio.blkbits = blkbits;
1230         sdio.blkfactor = i_blkbits - blkbits;
1231         sdio.block_in_file = offset >> blkbits;
1232
1233         sdio.get_block = get_block;
1234         dio->end_io = end_io;
1235         sdio.submit_io = submit_io;
1236         sdio.final_block_in_bio = -1;
1237         sdio.next_block_for_io = -1;
1238
1239         dio->iocb = iocb;
1240
1241         spin_lock_init(&dio->bio_lock);
1242         dio->refcount = 1;
1243
1244         dio->should_dirty = (iter->type == ITER_IOVEC);
1245         sdio.iter = iter;
1246         sdio.final_block_in_request =
1247                 (offset + iov_iter_count(iter)) >> blkbits;
1248
```
* inode_dio_begin을 통해 inode의 i_dio_count값을 증가시킴
* dio와 sdio 구조체에 정보를 채워 넣음

```c
1249         /*
1250          * In case of non-aligned buffers, we may need 2 more
1251          * pages since we need to zero out first and last block.
1252          */
1253         if (unlikely(sdio.blkfactor))
1254                 sdio.pages_in_io = 2;
1255
1256         sdio.pages_in_io += iov_iter_npages(iter, INT_MAX);
1257
1258         blk_start_plug(&plug);
```
* User 영역의 버퍼 주소가 page 단위로 정렬되어 있지 않으면, 2개의 추가 페이지가 필요함
* User 영역 버퍼의 페이지 개수를 sdio.pages_in_io에 더함
* plug 구조체를 초기화함

```c
1260         retval = do_direct_IO(dio, &sdio, &map_bh);
1261         if (retval)
1262                 dio_cleanup(dio, &sdio);
1263
1264         if (retval == -ENOTBLK) {
1265                 /*
1266                  * The remaining part of the request will be
1267                  * be handled by buffered I/O when we return
1268                  */
1269                 retval = 0;
1270         }
```
* [[do_direct_IO|static int do_direct_IO(struct dio *dio, struct dio_submit *sdio, struct buffer_head *map_bh)]] 를 통해 direct IO를 수행함

## Parameters