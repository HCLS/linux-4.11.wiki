## Code

```c
/* fs/read_write.c */
572 static inline loff_t file_pos_read(struct file *file)
573 {
574 	return file->f_pos;
575 }
576
577 static inline void file_pos_write(struct file *file, loff_t pos)
578 {
579	file->f_pos = pos;
580 }
```

## Overview

## Analysis

## Parameters
* 