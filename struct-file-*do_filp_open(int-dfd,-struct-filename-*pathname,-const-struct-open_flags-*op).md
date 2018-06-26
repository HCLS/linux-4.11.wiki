## Code
```c
/* fs/namei.c */
3616 struct file *do_filp_open(int dfd, struct filename *pathname,
3617                 const struct open_flags *op)
3618 {
3619         struct nameidata nd;
3620         int flags = op->lookup_flags;
3621         struct file *filp;
3622
3623         set_nameidata(&nd, dfd, pathname);
3624         filp = path_openat(&nd, op, flags | LOOKUP_RCU);
3625         if (unlikely(filp == ERR_PTR(-ECHILD)))
3626                 filp = path_openat(&nd, op, flags);
3627         if (unlikely(filp == ERR_PTR(-ESTALE)))
3628                 filp = path_openat(&nd, op, flags | LOOKUP_REVAL);
3629         restore_nameidata();
3630         return filp;
3631 }
```

## Overview

## Analysis
#### parameters 
* void

#### [[struct nameidata|struct nameidata]]

#### [[path_openat(&nd, op, flags (or) LOOKUP_RCU)|static struct file *path_openat(struct nameidata *nd, const struct open_flags *op, unsigned flags)]]