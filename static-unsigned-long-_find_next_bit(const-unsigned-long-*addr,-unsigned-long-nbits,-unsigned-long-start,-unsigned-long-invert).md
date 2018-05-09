## Code
```c
/* lib/find_bit.c */
 26 /*
 27  * This is a common helper function for find_next_bit and
 28  * find_next_zero_bit.  The difference is the "invert" argument, which
 29  * is XORed with each fetched word before searching it for one bits.
 30  */
 31 static unsigned long _find_next_bit(const unsigned long *addr,
 32                 unsigned long nbits, unsigned long start, unsigned long invert)
 33 {
 34         unsigned long tmp;
 35
 36         if (unlikely(start >= nbits))
 37                 return nbits;
 38
 39         tmp = addr[start / BITS_PER_LONG] ^ invert;
 40
 41         /* Handle 1st word. */
 42         tmp &= BITMAP_FIRST_WORD_MASK(start);
 43         start = round_down(start, BITS_PER_LONG);
 44
 45         while (!tmp) {
 46                 start += BITS_PER_LONG;
 47                 if (start >= nbits)
 48                         return nbits;
 49
 50                 tmp = addr[start / BITS_PER_LONG] ^ invert;
 51         }
 52
 53         return min(start + __ffs(tmp), nbits);
 54 }
```

## Overview

## Analysis
#### parameters