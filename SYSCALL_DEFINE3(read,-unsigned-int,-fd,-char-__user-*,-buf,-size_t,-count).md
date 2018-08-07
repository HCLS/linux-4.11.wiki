```c
 /* fs/read_write.c */
 582 SYSCALL_DEFINE3(read, unsigned int, fd, char __user *, buf, size_t, count)
 583 {
 584         struct fd f = fdget_pos(fd);
 585         ssize_t ret = -EBADF;
 586
 587         if (f.file) {
 588                 loff_t pos = file_pos_read(f.file);
 589                 ret = vfs_read(f.file, buf, count, &pos);
 590                 if (ret >= 0)
 591                         file_pos_write(f.file, pos);
 592                 fdput_pos(f);
 593         }
 594         return ret;
 595 }

```