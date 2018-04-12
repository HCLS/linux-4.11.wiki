## Code

```C
/* include/linux/fs.h */
2319 struct filename {
2320         const char              *name;  /* pointer to actual string */
2321         const __user char       *uptr;  /* original userland pointer */
2322         struct audit_names      *aname;
2323         int                     refcnt;
2324         const char              iname[];
2325 };
```

## Overview

## Analysis

#### Members 

* name :  
* uptr : 유저 영역에 있는 file이름을 가리키는 포인터
* aname : audit 시스템이 로그 파일로 캡쳐하기 위한 필드 정의
* refcnt : 참조 카운트
* iname[] : 
