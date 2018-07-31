## Code

```c
/* fs/open.c */

849 /**
850  * vfs_open - open the file at the given path
851  * @path: path to open
852  * @file: newly allocated file with f_flag initialized
853  * @cred: credentials to use
854  */
855 int vfs_open(const struct path *path, struct file *file,
856 	     const struct cred *cred)
857 {
858 	struct dentry *dentry = d_real(path->dentry, NULL, file->f_flags);
859 
860 	if (IS_ERR(dentry))
861 		return PTR_ERR(dentry);
862 
863 	file->f_path = *path;
864 	return do_dentry_open(file, d_backing_inode(dentry), NULL, cred);
865 }
866 
```

## Overview

## Analysis

* d_real() 함수를 통하여 주어진 path의 dentry를 반환함
* union/overlay 타입의 파일시스템인 경우, 오버레이 레이어에 의해 가려진 real dentry를 가져옴
* file 구조체에 path 정보를 설정
* do_dentry_open

[[do_dentry_open(file, d_backing_inode(dentry), NULL, cred)|static int do_dentry_open(struct file *f, struct inode *inode, int (*open)(struct inode *, struct file *), const struct cred *cred)]]

#### parameters

* path : open할 파일의 경로
* file : 새로 할당된 파일
* cred : 현재 process의 credential 정보