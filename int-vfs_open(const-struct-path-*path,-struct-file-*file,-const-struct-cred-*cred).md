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
867 struct file *dentry_open(const struct path *path, int flags,
868 			 const struct cred *cred)
869 {
870 	int error;
871 	struct file *f;
872 
873 	validate_creds(cred);
874 
875 	/* We must always pass in a valid mount pointer. */
876 	BUG_ON(!path->mnt);
877 
878 	f = get_empty_filp();
879 	if (!IS_ERR(f)) {
880 		f->f_flags = flags;
881 		error = vfs_open(path, f, cred);
882 		if (!error) {
883 			/* from now on we need fput() to dispose of f */
884 			error = open_check_o_direct(f);
885 			if (error) {
886 				fput(f);
887 				f = ERR_PTR(error);
888 			}
889 		} else { 
890 			put_filp(f);
891 			f = ERR_PTR(error);
892 		}
893 	}
894 	return f;
895 }
896 EXPORT_SYMBOL(dentry_open);

```

## Overview


## Analysis


#### parameters 