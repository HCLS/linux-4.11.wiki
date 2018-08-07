## Code
```c
 /* fs/read_write.c */
 582 SYSCALL_DEFINE3(read, unsigned int, fd, char __user *, buf, size_t, count)
 583 {
 584         struct fd f = fdget_pos(fd);
 585         ssize_t ret = -EBADF;
 586
 587         if (f.file) {
 588                 loff_t pos = file_pos_read(f.file);
 589                 ret = vfs_read(f.file, buf, count, &pos);
 590                 if (ret >= 0)
 591                         file_pos_write(f.file, pos);
 592                 fdput_pos(f);
 593         }
 594         return ret;
 595 }
```


## Overview
> _Read routine 분석의 시작점_
* fd를 통해 읽기를 시작할 pos를 찾고 read 실시


## Analysis

```c
 584         struct fd f = fdget_pos(fd);
 585         ssize_t ret = -EBADF;
```
* [[fdget_pos|static inline struct fd fdget_pos(int fd)]]를 이용해 인자로 받은 fd값을 가진 file의 fd 구조체를 불러옴. ret 값을 초기화 시킴

```c
 587         if (f.file) {
 588                 loff_t pos = file_pos_read(f.file);
 589                 ret = vfs_read(f.file, buf, count, &pos);
 590                 if (ret >= 0)
 591                         file_pos_write(f.file, pos);
 592                 fdput_pos(f);
 593         }
 594         return ret;
```
* fd를 제대로 불러왔으면 해당 파일의 pos를 [[file_pos_read|static inline loff_t file_pos_read(struct file *file)]]를 통해 불러옴. pos부터 read 시작
* [[vfs_read|ssize_t vfs_read(struct file *file, char __user *buf, size_t count, loff_t *pos)]]를 통해 읽음. read SYSTEMCALL의 핵심
* vfs_read를 통해 읽은 크기만큼 [[file_pos_write|static inline loff_t file_pos_read(struct file *file)]] 함수를 통해 pos를 변경
* [[fdput_pos|static inline struct fd fdget_pos(int fd)]]를 통해 get 이전 상태로 복구 👍 (명확하지 않음)


### Parameters
* read : system call 이름
* fd : 읽을 파일의 fd 번호
* buf : 읽어온 데이터를 유저영역에 저장하기 위한 버퍼
* count : 읽어올 크기