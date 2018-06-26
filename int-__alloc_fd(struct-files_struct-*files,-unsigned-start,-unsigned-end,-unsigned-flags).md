## Code
```c
/* fs/file.c */
494 /*
495  * allocate a file descriptor, mark it busy.
496  */
497 int __alloc_fd(struct files_struct *files,
498                unsigned start, unsigned end, unsigned flags)
499 {
500         unsigned int fd;
501         int error;
502         struct fdtable *fdt;
503
504         spin_lock(&files->file_lock);
505 repeat:
506         fdt = files_fdtable(files);
507         fd = start;
508         if (fd < files->next_fd)
509                 fd = files->next_fd;
510
511         if (fd < fdt->max_fds)
512                 fd = find_next_fd(fdt, fd);
513
514         /*
515          * N.B. For clone tasks sharing a files structure, this test
516          * will limit the total number of files that can be opened.
517          */
518         error = -EMFILE;
519         if (fd >= end)
520                 goto out;
521
522         error = expand_files(files, fd);
523         if (error < 0)
524                 goto out;
525
526         /*
527          * If we needed to expand the fs array we
528          * might have blocked - try again.
529          */
530         if (error)
531                 goto repeat;
532
533         if (start <= files->next_fd)
534                 files->next_fd = fd + 1;
535
536         __set_open_fd(fd, fdt);
537         if (flags & O_CLOEXEC)
538                 __set_close_on_exec(fd, fdt);
539         else
540                 __clear_close_on_exec(fd, fdt);
541         error = fd;
542 #if 1
543         /* Sanity check */
544         if (rcu_access_pointer(fdt->fd[fd]) != NULL) {
545                 printk(KERN_WARNING "alloc_fd: slot %d not NULL!\n", fd);
546                 rcu_assign_pointer(fdt->fd[fd], NULL);
547         }
548 #endif
549
550 out:
551         spin_unlock(&files->file_lock);
552         return error;
553 }
```

## Overview
사용중이지 않은 fd를 bitmap 연산을 이용해서 start에서부터 확보

## Analysis
#### parameters 
* [[struct files_struct *files|struct files_struct]]
* unsigned start
* unsigned end
* unsigned flags


[[struct fdtable *fdt|struct fdtable]]
```c
500         unsigned int fd;
501         int error;
502         struct fdtable *fdt;
503
504         spin_lock(&files->file_lock);
```

```c
505 repeat:
506         fdt = files_fdtable(files);
507         fd = start;
508         if (fd < files->next_fd)
509                 fd = files->next_fd;
510
511         if (fd < fdt->max_fds)
512                 fd = find_next_fd(fdt, fd);
```
files_fdtable함수를 이용해서 files_struct 구조체에 있는 fdtable을 받아옴
비어있는 fd의 index를 가져옴 


[[find_next_fd(fdt, fd)|unsigned int find_next_fd(struct fdtable *fdt, unsigned int start)]]


```c
514         /*
515          * N.B. For clone tasks sharing a files structure, this test
516          * will limit the total number of files that can be opened.
517          */
518         error = -EMFILE;
519         if (fd >= end)
520                 goto out;
521
522         error = expand_files(files, fd);
523         if (error < 0)
524                 goto out;
525
526         /*
527          * If we needed to expand the fs array we
528          * might have blocked - try again.
529          */
530         if (error)
531                 goto repeat;
532
533         if (start <= files->next_fd)
534                 files->next_fd = fd + 1;
535
```
너무 많은 파일이 열려있어 세팅된 fd값이 end값을 넘어가면 out으로 보내서 에러 return

```c
536         __set_open_fd(fd, fdt);
537         if (flags & O_CLOEXEC)
538                 __set_close_on_exec(fd, fdt);
539         else
540                 __clear_close_on_exec(fd, fdt);
541         error = fd;
```
bitmap 세팅

```c
542 #if 1
543         /* Sanity check */
544         if (rcu_access_pointer(fdt->fd[fd]) != NULL) {
545                 printk(KERN_WARNING "alloc_fd: slot %d not NULL!\n", fd);
546                 rcu_assign_pointer(fdt->fd[fd], NULL);
547         }
548 #endif
549
```
할당받은 fd에 해당하는 fd array slot을 초기화함

```c
550 out:
551         spin_unlock(&files->file_lock);
552         return error;
553 }
```



