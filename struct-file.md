## Code
```c
/* /include/linux/fs.h */
835 struct file {
836	union {
837		struct llist_node	fu_llist;
838		struct rcu_head 	fu_rcuhead;
839	} f_u;
840	struct path		f_path;
841	struct inode		*f_inode;	/* cached value */
842	const struct file_operations	*f_op;
843
844	/*
845	 * Protects f_ep_links, f_flags.
846	 * Must not be taken from IRQ context.
847	 */
848	spinlock_t		f_lock;
849	atomic_long_t		f_count;
850	unsigned int 		f_flags;
851	fmode_t			f_mode;
852	struct mutex		f_pos_lock;
853	loff_t			f_pos;
854	struct fown_struct	f_owner;
855	const struct cred	*f_cred;
856	struct file_ra_state	f_ra;
857
858	u64			f_version;
859 #ifdef CONFIG_SECURITY
860	void			*f_security;
861 #endif
862	/* needed for tty driver, and maybe others */
863	void			*private_data;
864
865 #ifdef CONFIG_EPOLL
866	/* Used by fs/eventpoll.c to link all the hooks to this file */
867	struct list_head	f_ep_links;
868	struct list_head	f_tfile_llink;
869 #endif /* #ifdef CONFIG_EPOLL */
870	struct address_space	*f_mapping;
871 } __attribute__((aligned(4)));	/* lest something weird decides that 2 is OK */
```

## Overview
open된 file 관리

## Analysis

* fu_llist : 
* fu_rcuhead :
* f_path : file 경로
* f_inode : inode cache
* f_op : 파일 operation
* f_count : 참조 카운트
* f_flags : flag
* f_mode : open 모드
* f_pos : file의 offset
* f_mapping : 페이지 캐시 관리를 위한 address space
