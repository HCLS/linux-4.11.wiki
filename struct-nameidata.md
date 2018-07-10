
## Code
```c
/* /fs/namei.c */
506 struct nameidata {
507	struct path	path;
508	struct qstr	last;
509	struct path	root;
510	struct inode	*inode; /* path.dentry.d_inode */
511	unsigned int	flags;
512	unsigned	seq, m_seq;
513	int		last_type;
514	unsigned	depth;
515	int		total_link_count;
516	struct saved {
517		struct path link;
518		struct delayed_call done;
519		const char *name;
520		unsigned seq;
521	} *stack, internal[EMBEDDED_LEVELS];
522	struct filename	*name;
523	struct nameidata *saved;
524	struct inode	*link_inode;
525	unsigned	root_seq;
526	int		dfd;
527 };
```

## Overview

link_path_walk 함수의 컨텍스트. 탐색 작업에 필요한 정보가 저장됨

## Analysis

### Member
* path: 
