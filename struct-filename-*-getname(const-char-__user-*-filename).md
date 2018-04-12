## Code
```c
/* fs/namei.c */
 205 struct filename *
 206 getname(const char __user * filename)
 207 {
 208         return getname_flags(filename, 0, NULL);
 209 }
```

## Overview
flag없이 getname_flags를 호출한다.

## Analysis
#### parameters 
* const char __user * filename

***

#### [[struct filename * getname_flags(const char __user *filename, int flags, int *empty)|struct filename * getname_flags(const char __user *filename, int flags, int *empty)]]