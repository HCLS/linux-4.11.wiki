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

#### parameters 
* filp: 읽을 파일 구조체의 주소값
* buf: 읽은 데이터를 복사할 유저 영역의 버퍼
* len: 읽어올 byte 수
* ppos: 읽기를 시작할 위치