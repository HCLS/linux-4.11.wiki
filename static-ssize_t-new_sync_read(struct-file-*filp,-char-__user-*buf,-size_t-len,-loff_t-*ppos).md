## Code
```c
/* fs/read_write.c */
 429 static ssize_t new_sync_read(struct file *filp, char __user *buf, size_t len, loff_t *ppos)
 430 {
 431         struct iovec iov = { .iov_base = buf, .iov_len = len };
 432         struct kiocb kiocb;
 433         struct iov_iter iter;
 434         ssize_t ret;
 435
 436         init_sync_kiocb(&kiocb, filp);
 437         kiocb.ki_pos = *ppos;
 438         iov_iter_init(&iter, READ, &iov, 1, len);
 439
 440         ret = call_read_iter(filp, &kiocb, &iter);
 441         BUG_ON(ret == -EIOCBQUEUED);
 442         *ppos = kiocb.ki_pos;
 443         return ret;
 444 }
```

## Overview

## Analysis
```c
 431         struct iovec iov = { .iov_base = buf, .iov_len = len };
```
값을 복사할 버퍼와 읽고자 하는 size로 하나의 iovec 구조체를 생성함. readv/writev와 같이 복수의 iovec를 사용하지 않는 일반적인 read/write의 경우에도 하나의 iovec를 사용하여 처리함

```c
 436         init_sync_kiocb(&kiocb, filp);
```
[[kiocb|struct kiocb]] 구조체는 Kernel IO operation을 추적하기 위한 구조체임 👍  
kiocb 구조체에 읽고자 하는 파일 구조체의 주소값과 콜백 flags 값을 추출하여 저장함

```c
 440         ret = call_read_iter(filp, &kiocb, &iter);
```

코드가 간략해 따로 위키페이지를 만들지 않고 이 부분에서 설명함.
```c
/* include/linux/fs.h */
1724 static inline ssize_t call_read_iter(struct file *file, struct kiocb *kio,
1725 				     struct iov_iter *iter)
1726 {
1727 	return file->f_op->read_iter(kio, iter);
1728 }
```
결국, [[read_iter(kio, iter)|ssize_t generic_file_read_iter(struct kiocb *iocb, struct iov_iter *iter)]] 를 호출함.
file->f_op->read_iter를 호출하나, file system을 mount할 때, read_iter가 구현되어 있으면 그 read_iter하고, 반대의 경우는 generic_file_read_iter를 사용함. 이미 read_iter가 구현되어 있는 파일 시스템에는 EXT4, NFS, XFS 등임

#### parameters 
* filp: 읽을 파일 구조체의 주소값
* buf: 읽은 데이터를 복사할 유저 영역의 버퍼
* len: 읽어올 byte 수
* ppos: 읽기를 시작할 위치