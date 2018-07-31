## Code

```c
/* fs/open.c */
 700 static int do_dentry_open(struct file *f, struct inode *inode, int (*open)(struct inode *, struct file *), const struct cred *cred)
 701 {
 702         static const struct file_operations empty_fops = {};
 703         int error;
 704
 705         f->f_mode = OPEN_FMODE(f->f_flags) | FMODE_LSEEK |
 706                                 FMODE_PREAD | FMODE_PWRITE;
 707
 708         path_get(&f->f_path);
 709         f->f_inode = inode;
 710         f->f_mapping = inode->i_mapping;
 711
 712         if (unlikely(f->f_flags & O_PATH)) {
 713                 f->f_mode = FMODE_PATH;
 714                 f->f_op = &empty_fops;
 715                 return 0;
 716         }
 717
 718         if (f->f_mode & FMODE_WRITE && !special_file(inode->i_mode)) {
 719                 error = get_write_access(inode);
 720                 if (unlikely(error))
 721                         goto cleanup_file;
 722                 error = __mnt_want_write(f->f_path.mnt);
 723                 if (unlikely(error)) {
 724                         put_write_access(inode);
 725                         goto cleanup_file;
 726                 }
 727                 f->f_mode |= FMODE_WRITER;
 728         }
 729
 730         /* POSIX.1-2008/SUSv4 Section XSI 2.9.7 */
 731         if (S_ISREG(inode->i_mode) || S_ISDIR(inode->i_mode))
 732                 f->f_mode |= FMODE_ATOMIC_POS;
 733
 734         f->f_op = fops_get(inode->i_fop);
 735         if (unlikely(WARN_ON(!f->f_op))) {
 736                 error = -ENODEV;
 737                 goto cleanup_all;
 738         }
 739
 740         error = security_file_open(f, cred);
 741         if (error)
 742                 goto cleanup_all;
 743
 744         error = break_lease(locks_inode(f), f->f_flags);
 745         if (error)
 746                 goto cleanup_all;
 747
 748         if (!open)
 749                 open = f->f_op->open;
 750         if (open) {
 751                 error = open(inode, f);
 752                 if (error)
 753                         goto cleanup_all;
 754         }
 755         if ((f->f_mode & (FMODE_READ | FMODE_WRITE)) == FMODE_READ)
 756                 i_readcount_inc(inode);
 757         if ((f->f_mode & FMODE_READ) &&
 758              likely(f->f_op->read || f->f_op->read_iter))
 759                 f->f_mode |= FMODE_CAN_READ;
 760         if ((f->f_mode & FMODE_WRITE) &&
 761              likely(f->f_op->write || f->f_op->write_iter))
 762                 f->f_mode |= FMODE_CAN_WRITE;
 763
 764         f->f_flags &= ~(O_CREAT | O_EXCL | O_NOCTTY | O_TRUNC);
 765
 766         file_ra_state_init(&f->f_ra, f->f_mapping->host->i_mapping);
 767
 768         return 0;
 769
 770 cleanup_all:
 771         fops_put(f->f_op);
 772         if (f->f_mode & FMODE_WRITER) {
 773                 put_write_access(inode);
 774                 __mnt_drop_write(f->f_path.mnt);
 775         }
 776 cleanup_file:
 777         path_put(&f->f_path);
 778         f->f_path.mnt = NULL;
 779         f->f_path.dentry = NULL;
 780         f->f_inode = NULL;
 781         return error;
 782 }
```

## Overview

## Analysis

#### Parameters