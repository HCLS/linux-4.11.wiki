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

## Analysis

## Parameters
* 