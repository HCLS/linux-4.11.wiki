## Code
```c
/* include/linux/file.h */
64 static inline struct fd fdget_pos(int fd)
65 {
66 	return __to_fd(__fdget_pos(fd));
67 }
```

## Overview
* [[__fdget_pos(fd)|unsigned long __fdget_pos(unsigned int fd)]] 함수를 통해 file 구조체의 주소값과 그 하위 2비트를 이용한 flag 값을 읽어옴. [[__to_fd|static inline struct fd __to_fd(unsigned long v)]] 함수를 통해 file 구조체 주소값과 flag를 fd 구조체에 저장하여 리턴함

## Parameters
* fd : 불러올 file의 fd 번호

## Code
```c
69 static inline void fdput_pos(struct fd f)
70 {
71	if (f.flags & FDPUT_POS_UNLOCK)
72		__f_unlock_pos(f.file);
73	fdput(f);
74 }
```
## Overview
* file position에 atomic한 접근이 필요하여 f_pos_lock 락을 잡았던 경우, fdput을 수행하기 전 unlock하고 fdput 수행

## Parameters
* f : fdput을 실시할 struct fd