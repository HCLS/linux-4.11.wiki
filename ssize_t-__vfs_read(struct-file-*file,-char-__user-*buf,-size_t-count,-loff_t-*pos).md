## Code
```c
/* fs/read_write.c */
446 ssize_t __vfs_read(struct file *file, char __user *buf, size_t count,
447		   loff_t *pos)
448 {
449	if (file->f_op->read)
450		return file->f_op->read(file, buf, count, pos);
451	else if (file->f_op->read_iter)
452		return new_sync_read(file, buf, count, pos);
453	else
454		return -EINVAL;
455 }
```

## Overview 
* 대다수의 로컬파일시스템은 file 오퍼레이션 중 read_iter를 구현하고 read는 구현하지 않음. 따라서 [[new_sync_read|static ssize_t new_sync_read(struct file *filp, char __user *buf, size_t len, loff_t *ppos)]] 함수를 통해 memory management 영역에서 page cache와 함께 상호작용함

## Parameters
* file : 읽을 파일
* buf : 읽을 파일을 저장할 버퍼
* count : 읽어올 byte수
* pos : 읽기를 시작할 위치