## Bytes to shorts
```cpp
shorts = _mm_unpacklo_epi8(bytes, _mm_setzero_si128());
```

## Shorts to ints
```cpp
ints = _mm_unpacklo_epi16(shorts, _mm_setzero_si128());
```
