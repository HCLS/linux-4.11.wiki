## Code
```c
/* fs/namei.c */
3616 struct file *do_filp_open(int dfd, struct filename *pathname,
3617                 const struct open_flags *op)
3618 {
3619         struct nameidata nd;
3620         int flags = op->lookup_flags;
3621         struct file *filp;
3622
3623         set_nameidata(&nd, dfd, pathname);
3624         filp = path_openat(&nd, op, flags | LOOKUP_RCU);
3625         if (unlikely(filp == ERR_PTR(-ECHILD)))
3626                 filp = path_openat(&nd, op, flags);
3627         if (unlikely(filp == ERR_PTR(-ESTALE)))
3628                 filp = path_openat(&nd, op, flags | LOOKUP_REVAL);
3629         restore_nameidata();
3630         return filp;
3631 }
```

## Overview
경로명과 플래그를 기반으로 open하고자 하는 파일을 찾아 파일 구조체를 생성하고 주소값을 반환함

## Analysis
* [[set_nameidata(&nd, dfd, pathname)|static void set_nameidata(struct nameidata *p, int dfd, struct filename *name)]]경로 탐색을 위한 [[nameidata|struct nameidata]]를 준비함
* [[path_openat(&nd, op, flags (or) LOOKUP_RCU)|static struct file *path_openat(struct nameidata *nd, const struct open_flags *op, unsigned flags)]]을 이용하여 해당 경로에 위치한 file을 open 함
* restore_nameidata()를 이용하여 task_struct가 원래 가지고 있던 nameidata를 복원함

#### parameters 
* dfd : 탐색을 시작하는 디렉토리의 fd
* pathname : path 이름
* op : open시 사용되는 flags
