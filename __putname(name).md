# Code
```c
#define __putname(name)		kmem_cache_free(names_cachep, (void *)(name))
```

# Overview
names_cachep에 할당된 name object를 해제 

### parameters
* name : slab object 포인터