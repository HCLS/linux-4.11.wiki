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
* const unsigned long *addr : 실제 비트맵의 주소
* unsigned long nbits : 검색구간의 최대 인덱스
* unsigned long start : 검색구간의 시작 인덱스
* unsigned long invert : 탐색목적(0을 만날것이냐 1을 만날것이냐)에 따라 변경되는 값 

```c
 34         unsigned long tmp;
 35
 36         if (unlikely(start >= nbits))
 37                 return nbits;
 38
 39         tmp = addr[start / BITS_PER_LONG] ^ invert;
 40
```
* invert가 ~0UL인 경우

비트맵은 한번에 long 자료형 크기만큼 검사함 
검사하고자하는 구간의 값은 tmp에 저장됨

검색 시작 인덱스가 검색구간의 최대 인덱스보다 크거나 같은 경우 바로 최대 인덱스 값을 리턴함
최대 인덱스값을 리턴하는 것은 검색의 실패를 의미함

우선 검색 시작 인덱스가 포함된 구간(long 자료형 크기)의 모든 비트를 1과 XOR 함  
만약 해당구간에 사용중이지 않은 비트(0)가 있었다면 결과값은 0이 아니게 됨

```c
 41         /* Handle 1st word. */
 42         tmp &= BITMAP_FIRST_WORD_MASK(start);
 43         start = round_down(start, BITS_PER_LONG);
 44
```
BITMAP_FIRST_WORD_MASK를 통해 tmp 값중 검색시작 인덱스보다 작은 값에 해당하는 비트를 무효화 시킴
검색시작 인덱스가 포함된 검색구간의 시작 인덱스로 start를 설정

```c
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
tmp 값이 0이 아니면(구간에 0인 비트가 있다면) 루프를 탈출함
아니라면(구간에 모든 비트가 1이라면) 다음 구간 탐색을 시도함

__ffs는 tmp값에서 처음으로 0인 비트를 찾아서 offset을 리턴함
최종적으로 검색시작 인덱스로부터 0이 아닌 비트를 찾아 해당 인덱스를 리턴하고 실패한경우 검색 구간 최대 인덱스 값을 리턴함

👍 여기서부터👍 
_alloc_fd 함수의 마스킹 과정에 대한 이해
next_fd쪽을 좀 더 자세히 볼 예정
구조체에서 변수들의 의미 탐구