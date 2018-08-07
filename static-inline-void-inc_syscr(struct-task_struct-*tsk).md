## Code
```c
/* include/linux/sched/xacct.h */
4 /*
5  * Extended task accounting methods:
6  */

21 static inline void inc_syscr(struct task_struct *tsk)
22 {
23 	tsk->ioac.syscr++;
34 }
```

## Overview

## Analysis

## Parameters
* 
