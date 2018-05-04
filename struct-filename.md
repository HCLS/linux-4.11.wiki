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
파일이름을 저장 및 관리하기 위한 구조체

## Analysis

#### Members 

* name : 실제 문자열에 대한 포인터. 파일이름 문자열은 길이에 따라서 struct filename 구조체 안에 iname 필드에 저장되거나 filename 구조체 전체를 사용할 수 있다. name은 실제 문자열이 저장된 공간을 가리킨다. 
* uptr : 유저 영역에 있는 파일이름을 가리키는 포인터
* aname : audit 시스템이 로그 파일로 캡쳐하기 위한 필드 정의
* refcnt : 참조 카운트
* iname[] : 실제 문자열이 저장되는 flexible array(if(파일이름 길이 < EMBEDDED_NAME_MAX))
