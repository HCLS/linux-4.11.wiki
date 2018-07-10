```c  
 /* fs/namei.c */
 586 static void restore_nameidata(void)
 587 {
 588         struct nameidata *now = current->nameidata, *old = now->saved;
 589
 590         current->nameidata = old;
 591         if (old)
 592                 old->total_link_count = now->total_link_count;
 593         if (now->stack != now->internal)
 594                 kfree(now->stack);
 595 }
```

## Overview

## Analysis

## Parameter