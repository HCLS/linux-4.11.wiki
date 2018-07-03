## Code
```c
/* fs/namei.c */
529 static void set_nameidata(struct nameidata *p, int dfd, struct filename *name)
530 {
531	struct nameidata *old = current->nameidata;
532	p->stack = p->internal;
533	p->dfd = dfd;
534	p->name = name;
535	p->total_link_count = old ? old->total_link_count : 0;
536	p->saved = old;
537	current->nameidata = p;
538 }
```

## Overview

## Analysis

#### parameters
* 
* 