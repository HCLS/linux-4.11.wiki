## Code
```c
/* include/linux/fs.h */
274 struct kiocb {
275 	struct file		*ki_filp;
276 	loff_t			ki_pos;
277 	void (*ki_complete)(struct kiocb *iocb, long ret, long ret2);
278 	void			*private;
279 	int			ki_flags;
280 };
```

## Overview

## Analysis

## Parameters
* 