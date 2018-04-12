# Code
```c
#define __getname()		kmem_cache_alloc(names_cachep, GFP_KERNEL)
```

# Overview
names_cachep 슬랩할당자에 메모리 할당을 요청한다. PATH_MAX 사이즈인 4K 만큼을 확보해준다. 
