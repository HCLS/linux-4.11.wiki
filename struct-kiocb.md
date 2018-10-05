## Code
```c
/* include/linux/fs.h */
274 struct kiocb {
275 	struct file		*ki_filp;
276 	loff_t			ki_pos;
277 	void (*ki_complete)(struct kiocb *iocb, long ret, long ret2);
278 	void			*private;
279 	int			ki_flags;
280 };
```

## Overview

동기/비동기 IO 함수의 완료상태를 추적하기 위한 콜백 함수를 관리하는 구조체임

## Analysis

#### Member
* ki_filp: (읽거나 쓰고자 하는) 파일 포인터 
* ki_pos: 파일 위치 (file pos를 인자로 받아옴)
* ki_complete: 동기/비동기 IO 함수의 완료상태를 추적하기 위한 콜백 함수 👍 
* private: - 
* ki_flags: 파일 IO 관련 플래그 👍 