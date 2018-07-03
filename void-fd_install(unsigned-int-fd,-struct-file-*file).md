```c
/* fs/file.c */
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