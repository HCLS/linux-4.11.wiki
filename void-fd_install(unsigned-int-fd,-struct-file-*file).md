## Code
```c
/* fs/file.c */

584 /*
585  * Install a file pointer in the fd array.
586  *
587  * The VFS is full of places where we drop the files lock between
588  * setting the open_fds bitmap and installing the file in the file
589  * array.  At any such point, we are vulnerable to a dup2() race
590  * installing a file in the array before us.  We need to detect this and
591  * fput() the struct file we are about to overwrite in this case.
592  *
593  * It should never happen - if we allow dup2() do it, _really_ bad things
594  * will follow.
595  *
596  * NOTE: __fd_install() variant is really, really low-level; don't
597  * use it unless you are forced to by truly lousy API shoved down
598  * your throat.  'files' *MUST* be either current->files or obtained
599  * by get_files_struct(current) done by whoever had given it to you,
600  * or really bad things will happen.  Normally you want to use
601 * fd_install() instead.
602 */
603
604 void __fd_install(struct files_struct *files, unsigned int fd,
605 		struct file *file)
606 {
607	struct fdtable *fdt;
608
609	might_sleep();
610	rcu_read_lock_sched();
611
612	while (unlikely(files->resize_in_progress)) {
613		rcu_read_unlock_sched();
614		wait_event(files->resize_wait, !files->resize_in_progress);
615		rcu_read_lock_sched();
616	}
617	/* coupled with smp_wmb() in expand_fdtable() */
618	smp_rmb();
619	fdt = rcu_dereference_sched(files->fdt);
620	BUG_ON(fdt->fd[fd] != NULL);
621	rcu_assign_pointer(fdt->fd[fd], file);
622	rcu_read_unlock_sched();
623}
624
625 void fd_install(unsigned int fd, struct file *file)
626 {
627	__fd_install(current->files, fd, file);
628 }
```

## Overview

## Analysis

* [[file|struct file]] 구조체의 주소값을 [[files|struct files_struct]]->fdt->fd[fd]에 저장

#### parameter
* files : 설치할 fd array를 가지고 있는 [[files_struct|struct files_struct]] 구조체의 주소
* fd : 설치할 fd 번호
* file : 설치할 [[file|struct file]] 구조체의 주소