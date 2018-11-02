## Code 
``` c
/* mm/filemap.c */
1760 /**
1761  * do_generic_file_read - generic file read routine
1762  * @filp:       the file to read
1763  * @ppos:       current file position
1764  * @iter:       data destination
1765  * @written:    already copied
1766  *
1767  * This is a generic file read routine, and uses the
1768  * mapping->a_ops->readpage() function for the actual low-level stuff.
1769  *
1770  * This is really ugly. But the goto's actually try to clarify some
1771  * of the logic when it comes to error handling etc.
1772  */
1773 static ssize_t do_generic_file_read(struct file *filp, loff_t *ppos,
1774                 struct iov_iter *iter, ssize_t written)
1775 {
1776         struct address_space *mapping = filp->f_mapping;
1777         struct inode *inode = mapping->host;
1778         struct file_ra_state *ra = &filp->f_ra;
1779         pgoff_t index;
1780         pgoff_t last_index;
1781         pgoff_t prev_index;
1782         unsigned long offset;      /* offset into pagecache page */
1783         unsigned int prev_offset;
1784         int error = 0;
1785
1786         if (unlikely(*ppos >= inode->i_sb->s_maxbytes))
1787                 return 0;
1788         iov_iter_truncate(iter, inode->i_sb->s_maxbytes);
1789
1790         index = *ppos >> PAGE_SHIFT;
1791         prev_index = ra->prev_pos >> PAGE_SHIFT;
1792         prev_offset = ra->prev_pos & (PAGE_SIZE-1);
1793         last_index = (*ppos + iter->count + PAGE_SIZE-1) >> PAGE_SHIFT;
1794         offset = *ppos & ~PAGE_MASK;
1795
1796         for (;;) {
1797                 struct page *page;
1798                 pgoff_t end_index;
1799                 loff_t isize;
1800                 unsigned long nr, ret;
1801
1802                 cond_resched();
1803 find_page:
1804                 if (fatal_signal_pending(current)) {
1805                         error = -EINTR;
1806                         goto out;
1807                 }
1808
1809                 page = find_get_page(mapping, index);
1810                 if (!page) {
1811                         page_cache_sync_readahead(mapping,
1812                                         ra, filp,
1813                                         index, last_index - index);
1814                         page = find_get_page(mapping, index);
1815                         if (unlikely(page == NULL))
1816                                 goto no_cached_page;
1817                 }
1818                 if (PageReadahead(page)) {
1819                         page_cache_async_readahead(mapping,
1820                                         ra, filp, page,
1821                                         index, last_index - index);
1822                 }
1823                 if (!PageUptodate(page)) {
1824                         /*
1825                          * See comment in do_read_cache_page on why
1826                          * wait_on_page_locked is used to avoid unnecessarily
1827                          * serialisations and why it's safe.
1828                          */
1829                         error = wait_on_page_locked_killable(page);
1830                         if (unlikely(error))
1831                                 goto readpage_error;
1832                         if (PageUptodate(page))
1833                                 goto page_ok;
1834
1835                         if (inode->i_blkbits == PAGE_SHIFT ||
1836                                         !mapping->a_ops->is_partially_uptodate)
1837                                 goto page_not_up_to_date;
1838                         /* pipes can't handle partially uptodate pages */
1839                         if (unlikely(iter->type & ITER_PIPE))
1840                                 goto page_not_up_to_date;
1841                         if (!trylock_page(page))
1842                                 goto page_not_up_to_date;
1843                         /* Did it get truncated before we got the lock? */
1844                         if (!page->mapping)
1845                                 goto page_not_up_to_date_locked;
1846                         if (!mapping->a_ops->is_partially_uptodate(page,
1847                                                         offset, iter->count))
1848                                 goto page_not_up_to_date_locked;
1849                         unlock_page(page);
1850                 }
1851 page_ok:
1852                 /*
1853                  * i_size must be checked after we know the page is Uptodate.
1854                  *
1855                  * Checking i_size after the check allows us to calculate
1856                  * the correct value for "nr", which means the zero-filled
1857                  * part of the page is not copied back to userspace (unless
1858                  * another truncate extends the file - this is desired though).
1859                  */
1860
1861                 isize = i_size_read(inode);
1862                 end_index = (isize - 1) >> PAGE_SHIFT;
1863                 if (unlikely(!isize || index > end_index)) {
1864                         put_page(page);
1865                         goto out;
1866                 }
1867
1868                 /* nr is the maximum number of bytes to copy from this page */
1869                 nr = PAGE_SIZE;
1870                 if (index == end_index) {
1871                         nr = ((isize - 1) & ~PAGE_MASK) + 1;
1872                         if (nr <= offset) {
1873                                 put_page(page);
1874                                 goto out;
1875                         }
1876                 }
1877                 nr = nr - offset;
1878
1879                 /* If users can be writing to this page using arbitrary
1880                  * virtual addresses, take care about potential aliasing
1881                  * before reading the page on the kernel side.
1882                  */
1883                 if (mapping_writably_mapped(mapping))
1884                         flush_dcache_page(page);
1885
1886                 /*
1887                  * When a sequential read accesses a page several times,
1888                  * only mark it as accessed the first time.
1889                  */
1890                 if (prev_index != index || offset != prev_offset)
1891                         mark_page_accessed(page);
1892                 prev_index = index;
1893
1894                 /*
1895                  * Ok, we have the page, and it's up-to-date, so
1896                  * now we can copy it to user space...
1897                  */
1898
1899                 ret = copy_page_to_iter(page, offset, nr, iter);
1900                 offset += ret;
1901                 index += offset >> PAGE_SHIFT;
1902                 offset &= ~PAGE_MASK;
1903                 prev_offset = offset;
1904
1905                 put_page(page);
1906                 written += ret;
1907                 if (!iov_iter_count(iter))
1908                         goto out;
1909                 if (ret < nr) {
1910                         error = -EFAULT;
1911                         goto out;
1912                 }
1913                 continue;
1914
1915 page_not_up_to_date:
1916                 /* Get exclusive access to the page ... */
1917                 error = lock_page_killable(page);
1918                 if (unlikely(error))
1919                         goto readpage_error;
1920
1921 page_not_up_to_date_locked:
1922                 /* Did it get truncated before we got the lock? */
1923                 if (!page->mapping) {
1924                         unlock_page(page);
1925                         put_page(page);
1926                         continue;
1927                 }
1928
1929                 /* Did somebody else fill it already? */
1930                 if (PageUptodate(page)) {
1931                         unlock_page(page);
1932                         goto page_ok;
1933                 }
1934
1935 readpage:
1936                 /*
1937                  * A previous I/O error may have been due to temporary
1938                  * failures, eg. multipath errors.
1939                  * PG_error will be set again if readpage fails.
1940                  */
1941                 ClearPageError(page);
1942                 /* Start the actual read. The read will unlock the page. */
1943                 error = mapping->a_ops->readpage(filp, page);
1944
1945                 if (unlikely(error)) {
1946                         if (error == AOP_TRUNCATED_PAGE) {
1947                                 put_page(page);
1948                                 error = 0;
1949                                 goto find_page;
1950                         }
1951                         goto readpage_error;
1952                 }
1953
1954                 if (!PageUptodate(page)) {
1955                         error = lock_page_killable(page);
1956                         if (unlikely(error))
1957                                 goto readpage_error;
1958                         if (!PageUptodate(page)) {
1959                                 if (page->mapping == NULL) {
1960                                         /*
1961                                          * invalidate_mapping_pages got it
1962                                          */
1963                                         unlock_page(page);
1964                                         put_page(page);
1965                                         goto find_page;
1966                                 }
1967                                 unlock_page(page);
1968                                 shrink_readahead_size_eio(filp, ra);
1969                                 error = -EIO;
1970                                 goto readpage_error;
1971                         }
1972                         unlock_page(page);
1973                 }
1974
1975                 goto page_ok;
1976
1977 readpage_error:
1978                 /* UHHUH! A synchronous read error occurred. Report it */
1979                 put_page(page);
1980                 goto out;
1981
1982 no_cached_page:
1983                 /*
1984                  * Ok, it wasn't cached, so we need to create a new
1985                  * page..
1986                  */
1987                 page = page_cache_alloc_cold(mapping);
1988                 if (!page) {
1989                         error = -ENOMEM;
1990                         goto out;
1991                 }
1992                 error = add_to_page_cache_lru(page, mapping, index,
1993                                 mapping_gfp_constraint(mapping, GFP_KERNEL));
1994                 if (error) {
1995                         put_page(page);
1996                         if (error == -EEXIST) {
1997                                 error = 0;
1998                                 goto find_page;
1999                         }
2000                         goto out;
2001                 }
2002                 goto readpage;
2003         }
2004
2005 out:
2006         ra->prev_pos = prev_index;
2007         ra->prev_pos <<= PAGE_SHIFT;
2008         ra->prev_pos |= prev_offset;
2009
2010         *ppos = ((loff_t)index << PAGE_SHIFT) + offset;
2011         file_accessed(filp);
2012         return written ? written : error;
2013 }
```

## Overview
페이지 캐시의 데이터를 읽어 유저 영역으로 복사함. 캐시가 적중하지 못한 경우 장치로부터 데이터를 읽어 페이지 캐시를 생성함

* findpage
  * find_get_page 함수를 통해 address_space 에서 맵핑된 페이지를 탐색하고 참조를 가져옴
  * 캐시된 페이지가 없는 경우 page_cache_sync_readahead 함수를 통해 장치로부터 데이터를 readahead 방식으로 읽어 페이지를 캐시함
  * readahead를 사용하지 않는 경우 no_cached_page 레이블로 이동
* no_cached_page
  * 새로운 페이지를 할당 받음
  * readpage로 이동
* readpage
  * 장치로부터 데이터를 읽어 페이지를 캐시함
* page_ok
  * copy_page_to_iter 함수를 통해 유저 영역으로 복사함

## Analysis

```c
1803 find_page:
...
1809                 page = find_get_page(mapping, index);
```

* [[find_get_page|static inline struct page *find_get_page(struct address_space *mapping, pgoff_t offset)]]
함수를 통해 address_space 에서 맵핑된 페이지를 탐색하고 참조를 가져옴

## Parameter