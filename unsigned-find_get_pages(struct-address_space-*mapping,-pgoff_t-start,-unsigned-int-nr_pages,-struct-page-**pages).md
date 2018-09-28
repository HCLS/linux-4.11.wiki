## Code

```c
1438 /**
1439  * find_get_pages - gang pagecache lookup
1440  * @mapping:    The address_space to search
1441  * @start:      The starting page index
1442  * @nr_pages:   The maximum number of pages
1443  * @pages:      Where the resulting pages are placed
1444  *
1445  * find_get_pages() will search for and return a group of up to
1446  * @nr_pages pages in the mapping.  The pages are placed at @pages.
1447  * find_get_pages() takes a reference against the returned pages.
1448  *
1449  * The search returns a group of mapping-contiguous pages with ascending
1450  * indexes.  There may be holes in the indices due to not-present pages.
1451  *
1452  * find_get_pages() returns the number of pages which were found.
1453  */
1454 unsigned find_get_pages(struct address_space *mapping, pgoff_t start,
1455                             unsigned int nr_pages, struct page **pages)
1456 {
1457         struct radix_tree_iter iter;
1458         void **slot;
1459         unsigned ret = 0;
1460
1461         if (unlikely(!nr_pages))
1462                 return 0;
1463
1464         rcu_read_lock();
1465         radix_tree_for_each_slot(slot, &mapping->page_tree, &iter, start) {
1466                 struct page *head, *page;
1467 repeat:
1468                 page = radix_tree_deref_slot(slot);
1469                 if (unlikely(!page))
1470                         continue;
1471
1472                 if (radix_tree_exception(page)) {
1473                         if (radix_tree_deref_retry(page)) {
1474                                 slot = radix_tree_iter_retry(&iter);
1475                                 continue;
1476                         }
1477                         /*
1478                          * A shadow entry of a recently evicted page,
1479                          * or a swap entry from shmem/tmpfs.  Skip
1480                          * over it.
1481                          */
1482                         continue;
1483                 }
1484
1485                 head = compound_head(page);
1486                 if (!page_cache_get_speculative(head))
1487                         goto repeat;
1488
1489                 /* The page was split under us? */
1490                 if (compound_head(page) != head) {
1491                         put_page(head);
1492                         goto repeat;
1493                 }
1494
1495                 /* Has the page moved? */
1496                 if (unlikely(page != *slot)) {
1497                         put_page(head);
1498                         goto repeat;
1499                 }
1500
1501                 pages[ret] = page;
1502                 if (++ret == nr_pages)
1503                         break;
1504         }
1505
1506         rcu_read_unlock();
1507         return ret;
1508 }
```

## Overview

## Analysis

## Parameter