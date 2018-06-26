## Code
```c
/* fs/file.c */
203 /*
204  * Expand files.
205  * This function will expand the file structures, if the requested size exceeds
206  * the current capacity and there is room for expansion.
207  * Return <0 error code on error; 0 when nothing done; 1 when files were
208  * expanded and execution may have blocked.
209  * The files->file_lock should be held on entry, and will be held on exit.
210  */
211 static int expand_files(struct files_struct *files, unsigned int nr)
212         __releases(files->file_lock)
213         __acquires(files->file_lock)
214 {
215         struct fdtable *fdt;
216         int expanded = 0;
217
218 repeat:
219         fdt = files_fdtable(files);
220
221         /* Do we need to expand? */
222         if (nr < fdt->max_fds)
223                 return expanded;
224
225         /* Can we expand? */
226         if (nr >= sysctl_nr_open)
227                 return -EMFILE;
228
229         if (unlikely(files->resize_in_progress)) {
230                 spin_unlock(&files->file_lock);
231                 expanded = 1;
232                 wait_event(files->resize_wait, !files->resize_in_progress);
233                 spin_lock(&files->file_lock);
234                 goto repeat;
235         }
236
237         /* All good, so we try */
238         files->resize_in_progress = true;
239         expanded = expand_fdtable(files, nr);
240         files->resize_in_progress = false;
241
242         wake_up_all(&files->resize_wait);
243         return expanded;
244 }
```

## Overview

## Analysis
#### parameters 
* void