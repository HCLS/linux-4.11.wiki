## Code
```c
/* fs/read_write.c */
458 ssize_t vfs_read(struct file *file, char __user *buf, size_t count, loff_t *pos)
459 {
460	ssize_t ret;
461
462	if (!(file->f_mode & FMODE_READ))
463		return -EBADF;
464	if (!(file->f_mode & FMODE_CAN_READ))
465		return -EINVAL;
466	if (unlikely(!access_ok(VERIFY_WRITE, buf, count)))
467		return -EFAULT;
468
469	ret = rw_verify_area(READ, file, pos, count);
470	if (!ret) {
471		if (count > MAX_RW_COUNT)
472			count =  MAX_RW_COUNT;
473		ret = __vfs_read(file, buf, count, pos);
474		if (ret > 0) {
475			fsnotify_access(file);
476			add_rchar(current, ret);
477		}
478		inc_syscr(current);
479	}
480
481	return ret;
482 }
```

## Overview

## Analysis

```c
460	ssize_t ret;
461
462	if (!(file->f_mode & FMODE_READ))
463		return -EBADF;
464	if (!(file->f_mode & FMODE_CAN_READ))
465		return -EINVAL;
```
* read 가능한 file인지 확인(read 모드가 켜져있는지)
* read method가 있는지 확인(read file operation이 있는지 ex) O_PATH = empty_opath)


## Parameters
* *file : 읽을 파일
* *buf : 읽을 파일을 저장할 버퍼
* count : 읽어올 byte수
* *pos : 읽기를 시작할 위치