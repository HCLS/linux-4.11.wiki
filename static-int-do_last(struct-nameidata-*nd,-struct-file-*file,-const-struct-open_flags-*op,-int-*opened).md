## Code

```c
/* fs/namei.c */
3289 /*
3290  * Handle the last step of open()
3291  */
3292 static int do_last(struct nameidata *nd,
3293                    struct file *file, const struct open_flags *op,
3294                    int *opened)
3295 {
3296         struct dentry *dir = nd->path.dentry;
3297         int open_flag = op->open_flag;
3298         bool will_truncate = (open_flag & O_TRUNC) != 0;
3299         bool got_write = false;
3300         int acc_mode = op->acc_mode;
3301         unsigned seq;
3302         struct inode *inode;
3303         struct path path;
3304         int error;
3305
3306         nd->flags &= ~LOOKUP_PARENT;
3307         nd->flags |= op->intent;
3308
3309         if (nd->last_type != LAST_NORM) {
3310                 error = handle_dots(nd, nd->last_type);
3311                 if (unlikely(error))
3312                         return error;
3313                 goto finish_open;
3314         }
3315
3316         if (!(open_flag & O_CREAT)) {
3317                 if (nd->last.name[nd->last.len])
3318                         nd->flags |= LOOKUP_FOLLOW | LOOKUP_DIRECTORY;
3319                 /* we _can_ be in RCU mode here */
3320                 error = lookup_fast(nd, &path, &inode, &seq);
3321                 if (likely(error > 0))
3322                         goto finish_lookup;
3323
3324                 if (error < 0)
3325                         return error;
3326
3327                 BUG_ON(nd->inode != dir->d_inode);
3328                 BUG_ON(nd->flags & LOOKUP_RCU);
3329         } else {
3330                 /* create side of things */
3331                 /*
3332                  * This will *only* deal with leaving RCU mode - LOOKUP_JUMPED
3333                  * has been cleared when we got to the last component we are
3334                  * about to look up
3335                  */
3336                 error = complete_walk(nd);
3337                 if (error)
3338                         return error;
3339
3340                 audit_inode(nd->name, dir, LOOKUP_PARENT);
3341                 /* trailing slashes? */
3342                 if (unlikely(nd->last.name[nd->last.len]))
3343                         return -EISDIR;
3344         }
3345
3346         if (open_flag & (O_CREAT | O_TRUNC | O_WRONLY | O_RDWR)) {
3347                 error = mnt_want_write(nd->path.mnt);
3348                 if (!error)
3349                         got_write = true;
3350                 /*
3351                  * do _not_ fail yet - we might not need that or fail with
3352                  * a different error; let lookup_open() decide; we'll be
3353                  * dropping this one anyway.
3354                  */
3355         }
3356         if (open_flag & O_CREAT)
3357                 inode_lock(dir->d_inode);
3358         else
3359                 inode_lock_shared(dir->d_inode);
3360         error = lookup_open(nd, &path, file, op, got_write, opened);
3361         if (open_flag & O_CREAT)
3362                 inode_unlock(dir->d_inode);
3363         else
3364                 inode_unlock_shared(dir->d_inode);
3365
3366         if (error <= 0) {
3367                 if (error)
3368                         goto out;
3369
3370                 if ((*opened & FILE_CREATED) ||
3371                     !S_ISREG(file_inode(file)->i_mode))
3372                         will_truncate = false;
3373
3374                 audit_inode(nd->name, file->f_path.dentry, 0);
3375                 goto opened;
3376         }
3377
3378         if (*opened & FILE_CREATED) {
3379                 /* Don't check for write permission, don't truncate */
3380                 open_flag &= ~O_TRUNC;
3381                 will_truncate = false;
3382                 acc_mode = 0;
3383                 path_to_nameidata(&path, nd);
3384                 goto finish_open_created;
3385         }
3386
3387         /*
3388          * If atomic_open() acquired write access it is dropped now due to
3389          * possible mount and symlink following (this might be optimized away if
3390          * necessary...)
3391          */
3392         if (got_write) {
3393                 mnt_drop_write(nd->path.mnt);
3394                 got_write = false;
3395         }
3396
3397         error = follow_managed(&path, nd);
3398         if (unlikely(error < 0))
3399                 return error;
3400
3401         if (unlikely(d_is_negative(path.dentry))) {
3402                 path_to_nameidata(&path, nd);
3403                 return -ENOENT;
3404         }
3405
3406         /*
3407          * create/update audit record if it already exists.
3408          */
3409         audit_inode(nd->name, path.dentry, 0);
3410
3411         if (unlikely((open_flag & (O_EXCL | O_CREAT)) == (O_EXCL | O_CREAT))) {
3412                 path_to_nameidata(&path, nd);
3413                 return -EEXIST;
3414         }
3415
3416         seq = 0;        /* out of RCU mode, so the value doesn't matter */
3417         inode = d_backing_inode(path.dentry);
3418 finish_lookup:
3419         error = step_into(nd, &path, 0, inode, seq);
3420         if (unlikely(error))
3421                 return error;
3422 finish_open:
3423         /* Why this, you ask?  _Now_ we might have grown LOOKUP_JUMPED... */
3424         error = complete_walk(nd);
3425         if (error)
3426                 return error;
3427         audit_inode(nd->name, nd->path.dentry, 0);
3428         error = -EISDIR;
3429         if ((open_flag & O_CREAT) && d_is_dir(nd->path.dentry))
3430                 goto out;
3431         error = -ENOTDIR;
3432         if ((nd->flags & LOOKUP_DIRECTORY) && !d_can_lookup(nd->path.dentry))
3433                 goto out;
3434         if (!d_is_reg(nd->path.dentry))
3435                 will_truncate = false;
3436
3437         if (will_truncate) {
3438                 error = mnt_want_write(nd->path.mnt);
3439                 if (error)
3440                         goto out;
3441                 got_write = true;
3442         }
3443 finish_open_created:
3444         error = may_open(&nd->path, acc_mode, open_flag);
3445         if (error)
3446                 goto out;
3447         BUG_ON(*opened & FILE_OPENED); /* once it's opened, it's opened */
3448         error = vfs_open(&nd->path, file, current_cred());
3449         if (error)
3450                 goto out;
3451         *opened |= FILE_OPENED;
3452 opened:
3453         error = open_check_o_direct(file);
3454         if (!error)
3455                 error = ima_file_check(file, op->acc_mode, *opened);
3456         if (!error && will_truncate)
3457                 error = handle_truncate(file);
3458 out:
3459         if (unlikely(error) && (*opened & FILE_OPENED))
3460                 fput(file);
3461         if (unlikely(error > 0)) {
3462                 WARN_ON(1);
3463                 error = -EINVAL;
3464         }
3465         if (got_write)
3466                 mnt_drop_write(nd->path.mnt);
3467         return error;
3468 }
```

## Overview

## Analysis

```c
3316         if (!(open_flag & O_CREAT)) {
3317                 if (nd->last.name[nd->last.len])
3318                         nd->flags |= LOOKUP_FOLLOW | LOOKUP_DIRECTORY;
3319                 /* we _can_ be in RCU mode here */
3320                 error = lookup_fast(nd, &path, &inode, &seq);
3321                 if (likely(error > 0))
3322                         goto finish_lookup;
3323
3324                 if (error < 0)
3325                         return error;
3326
3327                 BUG_ON(nd->inode != dir->d_inode);
3328                 BUG_ON(nd->flags & LOOKUP_RCU);
```

* O_CREAT 플래그가 설정되어있지 않은 경우
* 마지막 요소를 탐색하여 inode 정보를 채움
  * 탐색에 성공하면 finish_lookup 레이블로 이동
  * 탐색에 실패하면 에러 리턴

```c
3329         } else {
3330                 /* create side of things */
3331                 /*
3332                  * This will *only* deal with leaving RCU mode - LOOKUP_JUMPED
3333                  * has been cleared when we got to the last component we are
3334                  * about to look up
3335                  */
3336                 error = complete_walk(nd);
3337                 if (error)
3338                         return error;
3339
3340                 audit_inode(nd->name, dir, LOOKUP_PARENT);
3341                 /* trailing slashes? */
3342                 if (unlikely(nd->last.name[nd->last.len]))
3343                         return -EISDIR;
3344         }
```

* 

* O_CREAT 플래그가 설정된 경우
* 

#### parameters 

* nd : 경로탐색 과정의 컨텍스트가 저장되어있는 nameidata
* file : 정보를 저장할 파일 구조체의 포인터
* op : open flags
* opened : 