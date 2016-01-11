## int16[] = int8[]
```cpp
shorts = _mm_unpacklo_epi8(bytes, _mm_setzero_si128());
```

## int32[] = int16[]
```cpp
ints = _mm_unpacklo_epi16(shorts, _mm_setzero_si128());
```

## int32[] = int16[] * int16[]
```cpp
low16 = _mm_mullo_epi16(a, b);
high16 = _mm_mulhi_epi16(a, b);
ints0 = _mm_unpacklo_epi16(low16, high16);
ints1 = _mm_unpackhi_epi16(low16, high16);
```
