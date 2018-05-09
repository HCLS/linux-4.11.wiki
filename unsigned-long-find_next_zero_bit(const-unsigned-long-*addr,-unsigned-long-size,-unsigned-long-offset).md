## Code
```c
 70 unsigned long find_next_zero_bit(const unsigned long *addr, unsigned long size,
 71                                  unsigned long offset)
 72 {
 73         return _find_next_bit(addr, size, offset, ~0UL);
 74 }
 75 EXPORT_SYMBOL(find_next_zero_bit);
```

## Overview

## Analysis
#### parameters

[[_find_next_bit(addr, size, offset, ~0UL)|static unsigned long _find_next_bit(const unsigned long *addr, unsigned long nbits, unsigned long start, unsigned long invert)]]
