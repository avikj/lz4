# hypercubical/

a machine-checked model of `read_variable_length` (`lib/lz4.c:2259-2289` at 0f21543), the decoder
of the 255-continued length fields of the block format, and of the encoder loop that writes them
(`lib/lz4.c:1246-1250`), in hypercubical, the language of the hyperactivity toolchain. `Rvl_t` is
`size_t`, so the model has a width: 64, and 32, where the accumulator check
`length > (Rvl_t)(-1)/2` is live. nothing outside this directory is touched.

| file | what it is |
|---|---|
| `rvl.hypercubical` | the decoder at both widths, the run form, the encoder, the proofs |
| `PROOF.txt` | the exact command and the checker's output |

## what is proved

no defect: the routine does what its comments say, at both widths. each by the checker computing
every case:

- `rvl-agrees-with-c`: value and bytes consumed equal the c on 600 random inputs of 0..6 bytes, at
  64 bits (the function verbatim) and at 32 bits (the same text with `Rvl_t = uint32_t`, since no
  32-bit libc is on the build box). harness below.
- `no-wrap-32`, `no-wrap-32-window`: the loop only continues from an accumulator ≤ 2^31-1, and
  2^31-1 + 255 < 2^32, so the 32-bit add never wraps before the check sees it.
- `run-is-rvl`, `run-value-64`, `run-from-is-run`: the field 255^m t decoded by the list loop equals
  the run form, and is 255·m + t at 64 bits, for every m ≤ 40 and t.
- `edge-127`, `edge-128`: 2^31-1 = 255·8421504 + 127. the 8,421,505-byte field 255^8421504 127
  decodes to 2^31-1 at 32 bits, and with final byte 128 it is `rvl_error`. the c, on the real bytes,
  gives the same (2147483646, 2147483647, 4294967295, 4294967295 for t = 126..129).
- `acc-8421440`, `accept-exact-32`: at 32 bits, for every run length within 64 of that edge and every
  final byte, the result is 255·m + t when that is ≤ 2^31-1 and `rvl_error` otherwise. acceptance
  is exactly value ≤ 2^31-1, so an accepted value is never `rvl_error`.
- `value-le-255-used`, `error-out-of-reach-64`: at 64 bits a field of u bytes decodes to at most
  255·u, so `rvl_error` = 2^64-1 would take more than 7.2·10^16 bytes of input.
- `round-trip`: decoding the encoder's output gives back the length, for every length 0 .. 20,000,
  at both widths.
- `max-input-decodes-32`: the longest literal extension the compressor writes,
  `LZ4_MAX_INPUT_SIZE - 15`, decodes at 32 bits, with 33,554,446 values to spare below 2^31-1.

## run it

with a hyperactivity checkout at `$HX` and `make build/cubical` done there, from any scratch
directory (the checker writes its store into the working directory):

```sh
CUBICAL_NOCACHE=1 $HX/build/cubical --read $HX/lib/core.hypercubical /path/to/lz4/hypercubical/rvl.hypercubical
```

the last line reads `N passed, 0 failed`. the core alone is 189 definitions, so the rest are this
file. the 8.4 million byte fields make this take about 7 minutes. the proof was checked with the
hyperactivity toolchain, and its output is in `PROOF.txt`.

## the c harness behind `rvl-agrees-with-c`

`rvl64.inc` is `sed -n 2259,2289p lib/lz4.c`. `rvl32.inc` is the same with
`typedef size_t Rvl_t` replaced by `typedef uint32_t Rvl32_t` and the names suffixed.

```c
/* read_variable_length, lib/lz4.c:2259-2289 verbatim (rvl64.inc), and the same text with Rvl_t = uint32_t
   (rvl32.inc: size_t as a 32-bit target has it). prints: bytes... | n | r64 used64 | r32 used32 */
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>
#include <assert.h>
typedef uint8_t BYTE;
#define LZ4_FORCE_INLINE static inline
#define unlikely(x) (x)
#define likely(x) (x)
#include "rvl64.inc"
#include "rvl32.inc"
int main(int argc,char**argv){
  srand(atoi(argv[1])); int count=atoi(argv[2]);
  for(int k=0;k<count;k++){
    BYTE b[8]; int n=rand()%7;
    for(int i=0;i<8;i++) b[i]= rand()%3 ? 255 : (BYTE)rand();
    const BYTE*p=b; size_t r64=read_variable_length(&p,b+n); long u64=p-b;
    const BYTE*q=b; uint32_t r32=read_variable_length32(&q,b+n); long u32=q-b;
    printf("%d",n); for(int i=0;i<n;i++) printf(" %u",b[i]);
    printf(" | %llu %ld %u %ld\n",(unsigned long long)r64,u64,r32,u32);
  }
  /* the 32-bit edge: m bytes of 255 then t */
  static BYTE big[8421600];
  for(int i=0;i<8421504;i++) big[i]=255;
  for(int t=126;t<=129;t++){ big[8421504]=(BYTE)t; const BYTE*q=big; uint32_t r=read_variable_length32(&q,big+8421505);
    fprintf(stderr,"edge m=8421504 t=%d -> %u used %ld\n",t,r,(long)(q-big)); }
}
```

built with `gcc -O1 harness.c`, run as `./harness 2026 600`.

## license

these files are under the bsd 2-clause license, as the rest of `lib/` (`lib/LICENSE`).
