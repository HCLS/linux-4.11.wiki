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

코드가 간략해 따로 위키페이지를 만들지 않고 이 부분에서 설명함
```c
/* include/linux/fs.h */
1724 static inline ssize_t call_read_iter(struct file *file, struct kiocb *kio,
1725 				     struct iov_iter *iter)
1726 {
1727 	return file->f_op->read_iter(kio, iter);
1728 }
```
[[read_iter(kio, iter)|ssize_t generic_file_read_iter(struct kiocb *iocb, struct iov_iter *iter)]] 를 호출함.
로컬파일시스템이 read_iter를 구현한 경우 해당 read_iter 함수를 호출하고, 그렇지 않은 경우 VFS에 구현되어 있는 generic_read_iter를 호출함 (일반적으로 로컬파일시스템은 read_iter를 자체구현함)

#### parameters 
* filp: 읽을 파일 구조체의 주소값
* buf: 읽은 데이터를 복사할 유저 영역의 버퍼
* len: 읽어올 byte 수
* ppos: 읽기를 시작할 위치