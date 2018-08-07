## Code
```c
/* include/linux/sched/xacct.h */
11 static inline void add_rchar(struct task_struct *tsk, ssize_t amt)
12 {
13	tsk->ioac.rchar += amt;
14 }
```

## Overview

## Analysis

## Parameters
* 