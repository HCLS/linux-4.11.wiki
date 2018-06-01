```c
/* /include/linux/fdtable.h */
struct fdtable {
	unsigned int max_fds;
	struct file __rcu **fd;      /* current fd array */
	unsigned long *close_on_exec;
	unsigned long *open_fds;
	unsigned long *full_fds_bits;
	struct rcu_head rcu;
};
```

## Overview

## Analysis

### Member
- max_fds: 현재 fdt가 저장할 수 있는 파일 포인터의 최대 개수
- fd : [[files_struct|struct files_struct]]의 fd_array 혹은 새로 생성된 파일 포인터 배열의 주소값

  * fd_array: fdtable이 한번도 확장되지 않았던 경우
  * fd_array가 아닌 다른 파일 포인터 배열 : fdtable이 확장되었던 경우
  
- close_on_exec : close_on_exec이 세팅되어있는 fd들을 표시하기위한 비트맵
- open_fds : 오픈된 fd들을 표기하기위한 비트맵
- full_fds_bits : open_fds 비트맵에서 모두 사용중인 구간(탐색단위 : long)의 indices를 나타내기 위한 비트맵. 성능 최적화를 위해 사용한다 ( cf) 비트맵 탐색은 한번에 long 사이즈 크기만큼 진행된다 )
- rcu : 그냥 rcu

