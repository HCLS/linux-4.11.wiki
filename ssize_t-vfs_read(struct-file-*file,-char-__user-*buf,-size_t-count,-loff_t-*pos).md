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

```c
466	if (unlikely(!access_ok(VERIFY_WRITE, buf, count)))
467		return -EFAULT;
```
* user space에서 write가 수행되어야할 buf에 대한 유효성 검사

```c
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
```
* [[rw_verify_area|int rw_verify_area(int read_write, struct file *file, const loff_t *ppos, size_t count)]]을 통해 해당파일의 pos부터 pos+count-1까지 READ가능한지 WRITE 가능한지 검사함
* 인자로 들어온 count가 시스템 상에 정해져있는 MAX_RW_COUNT 보다 크면 MAX_RW_COUNT로 변환함
* [[__vfs_read|ssize_t __vfs_read(struct file *file, char __user *buf, size_t count, loff_t *pos)]] 함수를 통해 file을 읽어옴
* 정상적으로 [[__vfs_read|ssize_t __vfs_read(struct file *file, char __user *buf, size_t count, loff_t *pos)]] 가 수행되면 [[fsnotify_access|static inline void fsnotify_access(struct file *file)]]와 [[add_rchar|static inline void add_rchar(struct task_struct *tsk, ssize_t amt)]]를 통해 처리함(👍)
* [[inc_syscr|static inline void inc_syscr(struct task_struct *tsk)]]를 통해 file이 read된 횟수를 증가시킴

## Parameters
* *file : 읽을 파일
* *buf : 읽을 파일을 저장할 버퍼
* count : 읽어올 byte수
* *pos : 읽기를 시작할 위치