## Constant size byte-shift YMM register
http://stackoverflow.com/a/25264853

## Variable size byte-shift and funnel shift YMM regsiter
[Sample code](https://github.com/beru/simd_test/blob/master/main.cpp)

## int32[] = int16[] * int16[]
```cpp
low16 = _mm256_mullo_epi16(a, b);
high16 = _mm256_mulhi_epi16(a, b);
ints0 = _mm256_unpacklo_epi16(low16, high16);
ints1 = _mm256_unpackhi_epi16(low16, high16);
```
