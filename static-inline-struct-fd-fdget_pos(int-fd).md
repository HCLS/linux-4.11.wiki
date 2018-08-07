## Code
```c
/* include/linux/file.h */
64 static inline struct fd fdget_pos(int fd)
65 {
66 	return __to_fd(__fdget_pos(fd));
67 }
68
69 static inline void fdput_pos(struct fd f)
70 {
71	if (f.flags & FDPUT_POS_UNLOCK)
72		__f_unlock_pos(f.file);
73	fdput(f);
74 }
```

## Overview

## Analysis

## Parameters
* 