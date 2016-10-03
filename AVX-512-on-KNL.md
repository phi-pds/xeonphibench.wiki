[Colfax - Guide to Automatic Vectorization with Intel AVX-512 Instructions in Knights Landing Processors](http://colfaxresearch.com/knl-avx512/)

위 문서에 AVX512 벡터 명령어에 대한 설명이 잘 나와 있음.
* GCC는 버전 4.9.1부터 Xeon Phi KNL에서 AVX-512 명령어를 정상적으로 지원하는 binary를 만들 수 있다고 함.
* Xeon & Xeon Phi 공통
    - AVX512-F  : Fundamental - 벡터/마스크에 대한 Vectorized된 산술, 비교, 형변환, 데이터 이동, 비트 연산
    - AVX512-CD : Conflict detection
* Xeon Phi KNL에서만 지원하는 목록
    - AVX512-ER : Exponential & reciprocal
    - AVX512-PF : Prefetch
* Xeon (Skylake)
    - AVX512-BW/DQ/VL
    - AVX512-IFMA/VBMI (?)

# Links to Related Online Documents
* [How to Detect KNL Instruction Support](https://software.intel.com/en-us/articles/how-to-detect-knl-instruction-support)
* [Intel Compiler Optimization and Building for KNL (Slides)](https://www.alcf.anl.gov/files/Intel%20Compiler%20Optimization%20and%20Building%20for%20KNL.pdf)
* [Intel AVX512 Support on GCC (Slides)](https://gcc.gnu.org/wiki/cauldron2014?action=AttachFile&do=get&target=Cauldron14_AVX-512_Vector_ISA_Kirill_Yukhin_20140711.pdf)
* [GCC 6 change note (includes Skylake Xeon AVX512 support)](https://gcc.gnu.org/gcc-6/changes.html)