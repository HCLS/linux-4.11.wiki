## Code
```c
/* include/linux/file.h */
49 static inline struct fd __to_fd(unsigned long v)
50 {
51 	return (struct fd){(struct file *)(v & ~3),v & 3};
52 }
```

## Overview

## Analysis

## Parameters
* 