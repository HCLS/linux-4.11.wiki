## Code
```c
/* fs/read_write.c */
399 int rw_verify_area(int read_write, struct file *file, const loff_t *ppos, size_t count)
400 {
401	struct inode *inode;
402	loff_t pos;
403	int retval = -EINVAL;
404
405	inode = file_inode(file);
406	if (unlikely((ssize_t) count < 0))
407		return retval;
408	pos = *ppos;
409	if (unlikely(pos < 0)) {
410		if (!unsigned_offsets(file))
411			return retval;
412		if (count >= -pos) /* both values are in 0..LLONG_MAX */
413			return -EOVERFLOW;
414	} else if (unlikely((loff_t) (pos + count) < 0)) {
415		if (!unsigned_offsets(file))
416			return retval;
417	}
418
419	if (unlikely(inode->i_flctx && mandatory_lock(inode))) {
420		retval = locks_mandatory_area(inode, file, pos, pos + count - 1,
421				read_write == READ ? F_RDLCK : F_WRLCK);
422		if (retval < 0)
423			return retval;
424	}
425	return security_file_permission(file,
426				read_write == READ ? MAY_READ : MAY_WRITE);
427 }
```

## Overview

## Analysis

## Parameters
* 