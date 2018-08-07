## Code
```c
/* include/linux/fsnotify.h */
174 /*
175  * fsnotify_access - file was read
176  */
177 static inline void fsnotify_access(struct file *file)
178 {
179	const struct path *path = &file->f_path;
180	struct inode *inode = path->dentry->d_inode;
181	__u32 mask = FS_ACCESS;
182
183	if (S_ISDIR(inode->i_mode))
184		mask |= FS_ISDIR;
185
186	if (!(file->f_mode & FMODE_NONOTIFY)) {
187		fsnotify_parent(path, NULL, mask);
188		fsnotify(inode, mask, path, FSNOTIFY_EVENT_PATH, NULL, 0);
189	}
190 }
```

## Overview

## Analysis

## Parameters
* 