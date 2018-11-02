## Code

```c
fs/ext2/inode.c
 775 int ext2_get_block(struct inode *inode, sector_t iblock,
 776                 struct buffer_head *bh_result, int create)
 777 {
 778         unsigned max_blocks = bh_result->b_size >> inode->i_blkbits;
 779         bool new = false, boundary = false;
 780         u32 bno;
 781         int ret;
 782
 783         ret = ext2_get_blocks(inode, iblock, max_blocks, &bno, &new, &boundary,
 784                         create);
 785         if (ret <= 0)
 786                 return ret;
 787
 788         map_bh(bh_result, inode->i_sb, bno);
 789         bh_result->b_size = (ret << inode->i_blkbits);
 790         if (new)
 791                 set_buffer_new(bh_result);
 792         if (boundary)
 793                 set_buffer_boundary(bh_result);
 794         return 0;
 795
 796 }
```

## Overview

## Analysis
[[ext2_get_blocks|static int ext2_get_blocks(struct inode *inode, sector_t iblock, unsigned long maxblocks, u32 *bno, bool *new, bool *boundary, int create)]]

## Parameter
