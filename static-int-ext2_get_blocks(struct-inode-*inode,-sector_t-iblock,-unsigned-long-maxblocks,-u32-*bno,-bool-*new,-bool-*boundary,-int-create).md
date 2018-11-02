## Code

```c
fs/ext2/inode.c
 602 /*
 603  * Allocation strategy is simple: if we have to allocate something, we will
 604  * have to go the whole way to leaf. So let's do it before attaching anything
 605  * to tree, set linkage between the newborn blocks, write them if sync is
 606  * required, recheck the path, free and repeat if check fails, otherwise
 607  * set the last missing link (that will protect us from any truncate-generated
 608  * removals - all blocks on the path are immune now) and possibly force the
 609  * write on the parent block.
 610  * That has a nice additional property: no special recovery from the failed
 611  * allocations is needed - we simply release blocks and do not touch anything
 612  * reachable from inode.
 613  *
 614  * `handle' can be NULL if create == 0.
 615  *
 616  * return > 0, # of blocks mapped or allocated.
 617  * return = 0, if plain lookup failed.
 618  * return < 0, error case.
 619  */
 620 static int ext2_get_blocks(struct inode *inode,
 621                            sector_t iblock, unsigned long maxblocks,
 622                            u32 *bno, bool *new, bool *boundary,
 623                            int create)
 624 {
 625         int err;
 626         int offsets[4];
 627         Indirect chain[4];
 628         Indirect *partial;
 629         ext2_fsblk_t goal;
 630         int indirect_blks;
 631         int blocks_to_boundary = 0;
 632         int depth;
 633         struct ext2_inode_info *ei = EXT2_I(inode);
 634         int count = 0;
 635         ext2_fsblk_t first_block = 0;
 636
 637         BUG_ON(maxblocks == 0);
 638
 639         depth = ext2_block_to_path(inode,iblock,offsets,&blocks_to_boundary);
 640
 641         if (depth == 0)
 642                 return -EIO;
 643
 644         partial = ext2_get_branch(inode, depth, offsets, chain, &err);
 645         /* Simplest case - block found, no allocation needed */
 646         if (!partial) {
 647                 first_block = le32_to_cpu(chain[depth - 1].key);
 648                 count++;
 649                 /*map more blocks*/
 650                 while (count < maxblocks && count <= blocks_to_boundary) {
 651                         ext2_fsblk_t blk;
 652
 653                         if (!verify_chain(chain, chain + depth - 1)) {
 654                                 /*
 655                                  * Indirect block might be removed by
 656                                  * truncate while we were reading it.
 657                                  * Handling of that case: forget what we've
 658                                  * got now, go to reread.
 659                                  */
 660                                 err = -EAGAIN;
 661                                 count = 0;
 662                                 break;
 663                         }
 664                         blk = le32_to_cpu(*(chain[depth-1].p + count));
 665                         if (blk == first_block + count)
 666                                 count++;
 667                         else
 668                                 break;
 669                 }
 670                 if (err != -EAGAIN)
 671                         goto got_it;
 672         }
 673
 674         /* Next simple case - plain lookup or failed read of indirect block */
 675         if (!create || err == -EIO)
 676                 goto cleanup;
 677
 678         mutex_lock(&ei->truncate_mutex);
 679         /*
 680          * If the indirect block is missing while we are reading
 681          * the chain(ext2_get_branch() returns -EAGAIN err), or
 682          * if the chain has been changed after we grab the semaphore,
 683          * (either because another process truncated this branch, or
 684          * another get_block allocated this branch) re-grab the chain to see if
 685          * the request block has been allocated or not.
 686          *
 687          * Since we already block the truncate/other get_block
 688          * at this point, we will have the current copy of the chain when we
 689          * splice the branch into the tree.
 690          */
 691         if (err == -EAGAIN || !verify_chain(chain, partial)) {
 692                 while (partial > chain) {
 693                         brelse(partial->bh);
 694                         partial--;
 695                 }
 696                 partial = ext2_get_branch(inode, depth, offsets, chain, &err);
 697                 if (!partial) {
 698                         count++;
 699                         mutex_unlock(&ei->truncate_mutex);
 700                         if (err)
 701                                 goto cleanup;
 702                         goto got_it;
 703                 }
 704         }
 705
 706         /*
 707          * Okay, we need to do block allocation.  Lazily initialize the block
 708          * allocation info here if necessary
 709         */
 710         if (S_ISREG(inode->i_mode) && (!ei->i_block_alloc_info))
 711                 ext2_init_block_alloc_info(inode);
 712
 713         goal = ext2_find_goal(inode, iblock, partial);
 714
 715         /* the number of blocks need to allocate for [d,t]indirect blocks */
 716         indirect_blks = (chain + depth) - partial - 1;
 717         /*
 718          * Next look up the indirect map to count the totoal number of
 719          * direct blocks to allocate for this branch.
 720          */
 721         count = ext2_blks_to_allocate(partial, indirect_blks,
 722                                         maxblocks, blocks_to_boundary);
 723         /*
 724          * XXX ???? Block out ext2_truncate while we alter the tree
 725          */
 726         err = ext2_alloc_branch(inode, indirect_blks, &count, goal,
 727                                 offsets + (partial - chain), partial);
 728
 729         if (err) {
 730                 mutex_unlock(&ei->truncate_mutex);
 731                 goto cleanup;
 732         }
 733
 734         if (IS_DAX(inode)) {
 735                 /*
 736                  * We must unmap blocks before zeroing so that writeback cannot
 737                  * overwrite zeros with stale data from block device page cache.
 738                  */
 739                 clean_bdev_aliases(inode->i_sb->s_bdev,
 740                                    le32_to_cpu(chain[depth-1].key),
 741                                    count);
 742                 /*
 743                  * block must be initialised before we put it in the tree
 744                  * so that it's not found by another thread before it's
 745                  * initialised
 746                  */
 747                 err = sb_issue_zeroout(inode->i_sb,
 748                                 le32_to_cpu(chain[depth-1].key), count,
 749                                 GFP_NOFS);
 750                 if (err) {
 751                         mutex_unlock(&ei->truncate_mutex);
 752                         goto cleanup;
 753                 }
 754         }
 755         *new = true;
 756
 757         ext2_splice_branch(inode, iblock, partial, indirect_blks, count);
 758         mutex_unlock(&ei->truncate_mutex);
 759 got_it:
 760         if (count > blocks_to_boundary)
 761                 *boundary = true;
 762         err = count;
 763         /* Clean up and exit */
 764         partial = chain + depth - 1;    /* the whole chain */
 765 cleanup:
 766         while (partial > chain) {
 767                 brelse(partial->bh);
 768                 partial--;
 769         }
 770         if (err > 0)
 771                 *bno = le32_to_cpu(chain[depth-1].key);
 772         return err;
 773 }
```

## Overview

## Analysis

## Parameter
