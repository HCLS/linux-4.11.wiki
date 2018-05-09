## Code
```c
/* lib/find_bit.c */
 58 /*
 59  * Find the next set bit in a memory region.
 60  */
 61 unsigned long find_next_bit(const unsigned long *addr, unsigned long size,
 62                             unsigned long offset)
 63 {
 64         return _find_next_bit(addr, size, offset, 0UL);
 65 }
 66 EXPORT_SYMBOL(find_next_bit);
```

## Overview

## Analysis
#### parameters

[[_find_next_bit(addr, size, offset, 0UL)|static unsigned long _find_next_bit(const unsigned long *addr, unsigned long nbits, unsigned long start, unsigned long invert)]]
