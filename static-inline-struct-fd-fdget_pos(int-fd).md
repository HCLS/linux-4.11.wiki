## Code
```c
/* include/linux/file.h */
64 static inline struct fd fdget_pos(int fd)
65 {
66 	return __to_fd(__fdget_pos(fd));
67 }
```

## Overview
* [[__to_fd|static inline struct fd __to_fd(unsigned long v)]]([[__fdget_pos(fd)|unsigned long __fdget_pos(unsigned int fd)]]) 함수를 통해 fd를 읽어옴 👍 여기서부터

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
* flag 확인 후 fdput을 실시

## Parameters
* f : fdput을 실시할 struct fd