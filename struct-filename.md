## Code

```C
/* include/linux/fs.h */
2319 struct filename {
2320         const char              *name;  /* pointer to actual string */
2321         const __user char       *uptr;  /* original userland pointer */
2322         struct audit_names      *aname;
2323         int                     refcnt;
2324         const char              iname[];
2325 };
```

## Overview

## Analysis

#### Members 

* name :  
* uptr : 
* aname : 
* refcnt :
* iname[] : 
