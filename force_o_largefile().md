## Code
```c
 14 #define force_o_largefile() (BITS_PER_LONG != 32)
```

## Overview
file의 offset을 다루는 off_t 자료형의 크기는 long과 같다.  
시스템의 long 타입이 32비트인지 64비트인지 확인해서 open함수가 offset 크기에 맞춰서 동작할 수 있도록 해준다.  

## Analysis
#### parameters 
* void