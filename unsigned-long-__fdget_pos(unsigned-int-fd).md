## Code
```c
/* fs/file.c */
773 unsigned long __fdget_pos(unsigned int fd)
774 {
775	unsigned long v = __fdget(fd);
776	struct file *file = (struct file *)(v & ~3);
777
778	if (file && (file->f_mode & FMODE_ATOMIC_POS)) {
779		if (file_count(file) > 1) {
780			v |= FDPUT_POS_UNLOCK;
781			mutex_lock(&file->f_pos_lock);
782		}
783	}
784	return v;
785 }
```

## Overview

## Analysis

## Parameters
* fd : 파일 디스크립터 번호