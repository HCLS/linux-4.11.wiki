```c

/* mm/filemap.c */

255 static inline struct page *find_get_page(struct address_space *mapping,
256                                         pgoff_t offset)
257 {
258         return pagecache_get_page(mapping, offset, 0, 0);
259 }

1269 /**
1270  * pagecache_get_page - find and get a page reference
1271  * @mapping: the address_space to search
1272  * @offset: the page index
1273  * @fgp_flags: PCG flags
1274  * @gfp_mask: gfp mask to use for the page cache data page allocation
1275  *
1276  * Looks up the page cache slot at @mapping & @offset.
1277  *
1278  * PCG flags modify how the page is returned.
1279  *
1280  * FGP_ACCESSED: the page will be marked accessed
1281  * FGP_LOCK: Page is return locked
1282  * FGP_CREAT: If page is not present then a new page is allocated using
1283  *              @gfp_mask and added to the page cache and the VM's LRU
1284  *              list. The page is returned locked and with an increased
1285  *              refcount. Otherwise, %NULL is returned.
1286  *
1287  * If FGP_LOCK or FGP_CREAT are specified then the function may sleep even
1288  * if the GFP flags specified for FGP_CREAT are atomic.
1289  *
1290  * If there is a page cache page, it is returned with an increased refcount.
1291  */
1292 struct page *pagecache_get_page(struct address_space *mapping, pgoff_t offset,
1293         int fgp_flags, gfp_t gfp_mask)
1294 {
1295         struct page *page;
1296
1297 repeat:
1298         page = find_get_entry(mapping, offset);
1299         if (radix_tree_exceptional_entry(page))
1300                 page = NULL;
1301         if (!page)
1302                 goto no_page;
1303
1304         if (fgp_flags & FGP_LOCK) {
1305                 if (fgp_flags & FGP_NOWAIT) {
1306                         if (!trylock_page(page)) {
1307                                 put_page(page);
1308                                 return NULL;
1309                         }
1310                 } else {
1311                         lock_page(page);
1312                 }
1313
1314                 /* Has the page been truncated? */
1315                 if (unlikely(page->mapping != mapping)) {
1316                         unlock_page(page);
1317                         put_page(page);
1318                         goto repeat;
1319                 }
1320                 VM_BUG_ON_PAGE(page->index != offset, page);
1321         }
1322
1323         if (page && (fgp_flags & FGP_ACCESSED))
1324                 mark_page_accessed(page);
1325
1326 no_page:
1327         if (!page && (fgp_flags & FGP_CREAT)) {
1328                 int err;
1329                 if ((fgp_flags & FGP_WRITE) && mapping_cap_account_dirty(mapping))
1330                         gfp_mask |= __GFP_WRITE;
1331                 if (fgp_flags & FGP_NOFS)
1332                         gfp_mask &= ~__GFP_FS;
1333
1334                 page = __page_cache_alloc(gfp_mask);
1335                 if (!page)
1336                         return NULL;
1337
1338                 if (WARN_ON_ONCE(!(fgp_flags & FGP_LOCK)))
1339                         fgp_flags |= FGP_LOCK;
1340
1341                 /* Init accessed so avoid atomic mark_page_accessed later */
1342                 if (fgp_flags & FGP_ACCESSED)
1343                         __SetPageReferenced(page);
1344
1345                 err = add_to_page_cache_lru(page, mapping, offset,
1346                                 gfp_mask & GFP_RECLAIM_MASK);
1347                 if (unlikely(err)) {
1348                         put_page(page);
1349                         page = NULL;
1350                         if (err == -EEXIST)
1351                                 goto repeat;
1352                 }
1353         }
1354
1355         return page;
1356 }
1357 EXPORT_SYMBOL(pagecache_get_page);
```

## Overview

## Analysis

## Parameter