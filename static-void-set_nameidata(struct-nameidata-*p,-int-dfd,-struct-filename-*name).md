## Code
```c
/* fs/namei.c */
529 static void set_nameidata(struct nameidata *p, int dfd, struct filename *name)
530 {
531	struct nameidata *old = current->nameidata;
532	p->stack = p->internal;
533	p->dfd = dfd;
534	p->name = name;
535	p->total_link_count = old ? old->total_link_count : 0;
536	p->saved = old;
537	current->nameidata = p;
538 }
```

## Overview

탐색에 필요한 정보를 저장하고 현재 [[task_struct|struct task_struct]]의 [[nameidata|struct nameidata]]를 백업한 뒤 대체함

#### parameters
* p : 탐색에 사용할 [[nameidata|struct nameidata]] 구조체의 주소
* dfd : 탐색을 시작하는 디렉토리의 fd
* name : 찾고자 하는 파일의 경로