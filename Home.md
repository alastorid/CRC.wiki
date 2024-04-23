Welcome to the CRC wiki!


7950x smt on 6400-CL32
````
--------------------------------|------------|---------------------------------
 Option                         | Result     | Performance
--------------------------------|------------|---------------------------------
 Option 1:  Naive    - CF Jump  | 0xa0b96c51 |    63.8 MB/s | 0.13 bits/cycle
 Option 2:  Naive    - Mul Mask | 0xa0b96c51 |   135.6 MB/s | 0.27 bits/cycle
 Option 3:  Naive    - Bit Mask | 0xa0b96c51 |   168.7 MB/s | 0.34 bits/cycle
 Option 5:  Naive    - CPP      | 0xa0b96c51 |   222.3 MB/s | 0.44 bits/cycle
 Option 4:  Naive    - Cmove    | 0xa0b96c51 |   222.9 MB/s | 0.45 bits/cycle
 Option 6:  Tabular  - 1 byte   | 0xa0b96c51 |   694.7 MB/s | 1.39 bits/cycle
 Option 7:  Tabular  - 2 bytes  | 0xa0b96c51 |  1110.2 MB/s | 2.22 bits/cycle
 Option 11: Hardware - 1 byte   | 0xa0b96c51 |  1858.2 MB/s | 3.72 bits/cycle
 Option 8:  Tabular  - 4 bytes  | 0xa0b96c51 |  1999.5 MB/s | 4.00 bits/cycle
 Option 9:  Tabular  - 8 bytes  | 0xa0b96c51 |  3479.9 MB/s | 6.96 bits/cycle
 Option 10: Tabular  - 16 bytes | 0xa0b96c51 |  5628.0 MB/s | 11.26 bits/cycle
 Option 12: Hardware - 8 bytes  | 0xa0b96c51 | 14816.0 MB/s | 29.63 bits/cycle
 Option 14: Golden   - AMD      | 0xa0b96c51 | 28094.1 MB/s | 56.19 bits/cycle
 Option 13: Golden   - Intel    | 0xa0b96c51 | 42930.6 MB/s | 85.86 bits/cycle
 Option 99: Naive-Gary S. Brown | 0xe0608c97 |   694.3 MB/s | 1.39 bits/cycle
 Option aa: NotCRC - XOR 1 byte | 0x0000001b | 134830.1 MB/s | 269.66 bits/cycle
 Option ms:  ntdll!RtlCrc32     | 0xbc2c34d3 |  6030.8 MB/s | 12.06 bits/cycle
 Option ms2: RtlComputeCrc32    | 0x1d75653d |   693.8 MB/s | 1.39 bits/cycle
--------------------------------|------------|---------------------------------
````

2696v4 2S 2400 16RDIMM ht off
````
--------------------------------|------------|---------------------------------
 Option                         | Result     | Performance
--------------------------------|------------|---------------------------------
 Option 1:  Naive    - CF Jump  | 0xa0b96c51 |    39.9 MB/s | 0.08 bits/cycle
 Option 2:  Naive    - Mul Mask | 0xa0b96c51 |    79.6 MB/s | 0.16 bits/cycle
 Option 3:  Naive    - Bit Mask | 0xa0b96c51 |    96.1 MB/s | 0.19 bits/cycle
 Option 5:  Naive    - CPP      | 0xa0b96c51 |   133.5 MB/s | 0.27 bits/cycle
 Option 4:  Naive    - Cmove    | 0xa0b96c51 |   133.9 MB/s | 0.27 bits/cycle
 Option 6:  Tabular  - 1 byte   | 0xa0b96c51 |   474.2 MB/s | 0.95 bits/cycle
 Option 7:  Tabular  - 2 bytes  | 0xa0b96c51 |   666.2 MB/s | 1.33 bits/cycle
 Option 11: Hardware - 1 byte   | 0xa0b96c51 |  1114.6 MB/s | 2.23 bits/cycle
 Option 8:  Tabular  - 4 bytes  | 0xa0b96c51 |  1145.0 MB/s | 2.29 bits/cycle
 Option 9:  Tabular  - 8 bytes  | 0xa0b96c51 |  2075.2 MB/s | 4.15 bits/cycle
 Option 10: Tabular  - 16 bytes | 0xa0b96c51 |  3450.1 MB/s | 6.90 bits/cycle
 Option 12: Hardware - 8 bytes  | 0xa0b96c51 |  8977.9 MB/s | 17.96 bits/cycle
 Option 14: Golden   - AMD      | 0xa0b96c51 | 17477.1 MB/s | 34.95 bits/cycle
 Option 13: Golden   - Intel    | 0xa0b96c51 | 24677.0 MB/s | 49.35 bits/cycle
 Option 99: Naive-Gary S. Brown | 0xe0608c97 |   471.6 MB/s | 0.94 bits/cycle
 Option aa: NotCRC - XOR 1 byte | 0x0000001b | 32441.2 MB/s | 64.88 bits/cycle
 Option ms:  ntdll!RtlCrc32     | 0xbc2c34d3 |  4093.5 MB/s | 8.19 bits/cycle
 Option ms2: RtlComputeCrc32    | 0x1d75653d |   483.7 MB/s | 0.97 bits/cycle
--------------------------------|------------|---------------------------------
````

2690v3 2S 2133 8LRDIMM ht on
````
--------------------------------|------------|---------------------------------
 Option                         | Result     | Performance
--------------------------------|------------|---------------------------------
 Option 1:  Naive    - CF Jump  | 0xa0b96c51 |    36.3 MB/s | 0.07 bits/cycle
 Option 2:  Naive    - Mul Mask | 0xa0b96c51 |    72.9 MB/s | 0.15 bits/cycle
 Option 3:  Naive    - Bit Mask | 0xa0b96c51 |    89.3 MB/s | 0.18 bits/cycle
 Option 5:  Naive    - CPP      | 0xa0b96c51 |    96.8 MB/s | 0.19 bits/cycle
 Option 4:  Naive    - Cmove    | 0xa0b96c51 |    93.2 MB/s | 0.19 bits/cycle
 Option 6:  Tabular  - 1 byte   | 0xa0b96c51 |   440.2 MB/s | 0.88 bits/cycle
 Option 7:  Tabular  - 2 bytes  | 0xa0b96c51 |   568.1 MB/s | 1.14 bits/cycle
 Option 11: Hardware - 1 byte   | 0xa0b96c51 |  1039.6 MB/s | 2.08 bits/cycle
 Option 8:  Tabular  - 4 bytes  | 0xa0b96c51 |   962.3 MB/s | 1.92 bits/cycle
 Option 9:  Tabular  - 8 bytes  | 0xa0b96c51 |  1799.4 MB/s | 3.60 bits/cycle
 Option 10: Tabular  - 16 bytes | 0xa0b96c51 |  3021.0 MB/s | 6.04 bits/cycle
 Option 12: Hardware - 8 bytes  | 0xa0b96c51 |  8384.2 MB/s | 16.77 bits/cycle
 Option 14: Golden   - AMD      | 0xa0b96c51 | 16012.8 MB/s | 32.03 bits/cycle
 Option 13: Golden   - Intel    | 0xa0b96c51 | 22901.7 MB/s | 45.80 bits/cycle
 Option 99: Naive-Gary S. Brown | 0xe0608c97 |   441.5 MB/s | 0.88 bits/cycle
 Option aa: NotCRC - XOR 1 byte | 0x0000001b | 30120.7 MB/s | 60.24 bits/cycle
 Option ms:  ntdll!RtlCrc32     | 0xbc2c34d3 |  3503.0 MB/s | 7.01 bits/cycle
 Option ms2: RtlComputeCrc32    | 0x1d75653d |   438.2 MB/s | 0.88 bits/cycle
--------------------------------|------------|---------------------------------
````

2696v2 2S 1866 16RDIMM ht on
````
--------------------------------|------------|---------------------------------
 Option                         | Result     | Performance
--------------------------------|------------|---------------------------------
 Option 1:  Naive    - CF Jump  | 0xa0b96c51 |    36.9 MB/s | 0.07 bits/cycle
 Option 2:  Naive    - Mul Mask | 0xa0b96c51 |    69.4 MB/s | 0.14 bits/cycle
 Option 3:  Naive    - Bit Mask | 0xa0b96c51 |    86.3 MB/s | 0.17 bits/cycle
 Option 5:  Naive    - CPP      | 0xa0b96c51 |    97.2 MB/s | 0.19 bits/cycle
 Option 4:  Naive    - Cmove    | 0xa0b96c51 |    93.3 MB/s | 0.19 bits/cycle
 Option 6:  Tabular  - 1 byte   | 0xa0b96c51 |   432.3 MB/s | 0.86 bits/cycle
 Option 7:  Tabular  - 2 bytes  | 0xa0b96c51 |   573.3 MB/s | 1.15 bits/cycle
 Option 11: Hardware - 1 byte   | 0xa0b96c51 |  1025.3 MB/s | 2.05 bits/cycle
 Option 8:  Tabular  - 4 bytes  | 0xa0b96c51 |   898.8 MB/s | 1.80 bits/cycle
 Option 9:  Tabular  - 8 bytes  | 0xa0b96c51 |  1714.5 MB/s | 3.43 bits/cycle
 Option 10: Tabular  - 16 bytes | 0xa0b96c51 |  2431.2 MB/s | 4.86 bits/cycle
 Option 12: Hardware - 8 bytes  | 0xa0b96c51 |  8191.8 MB/s | 16.38 bits/cycle
 Option 14: Golden   - AMD      | 0xa0b96c51 | 15559.4 MB/s | 31.12 bits/cycle
 Option 13: Golden   - Intel    | 0xa0b96c51 | 21587.2 MB/s | 43.17 bits/cycle
 Option 99: Naive-Gary S. Brown | 0xe0608c97 |   416.5 MB/s | 0.83 bits/cycle
 Option aa: NotCRC - XOR 1 byte | 0x0000001b | 23001.6 MB/s | 46.00 bits/cycle
 Option ms:  ntdll!RtlCrc32     | 0xbc2c34d3 |  3049.1 MB/s | 6.10 bits/cycle
 Option ms2: RtlComputeCrc32    | 0x1d75653d |   398.2 MB/s | 0.80 bits/cycle
--------------------------------|------------|---------------------------------
````

2667v2 2S 1866 16LRDIMM ht off
```
--------------------------------|------------|---------------------------------
 Option                         | Result     | Performance
--------------------------------|------------|---------------------------------
 Option 1:  Naive    - CF Jump  | 0xa0b96c51 |    41.9 MB/s | 0.08 bits/cycle
 Option 2:  Naive    - Mul Mask | 0xa0b96c51 |    80.4 MB/s | 0.16 bits/cycle
 Option 3:  Naive    - Bit Mask | 0xa0b96c51 |    92.4 MB/s | 0.18 bits/cycle
 Option 5:  Naive    - CPP      | 0xa0b96c51 |   108.1 MB/s | 0.22 bits/cycle
 Option 4:  Naive    - Cmove    | 0xa0b96c51 |   107.8 MB/s | 0.22 bits/cycle
 Option 6:  Tabular  - 1 byte   | 0xa0b96c51 |   470.3 MB/s | 0.94 bits/cycle
 Option 7:  Tabular  - 2 bytes  | 0xa0b96c51 |   663.7 MB/s | 1.33 bits/cycle
 Option 11: Hardware - 1 byte   | 0xa0b96c51 |  1128.7 MB/s | 2.26 bits/cycle
 Option 8:  Tabular  - 4 bytes  | 0xa0b96c51 |   979.9 MB/s | 1.96 bits/cycle
 Option 9:  Tabular  - 8 bytes  | 0xa0b96c51 |  1921.2 MB/s | 3.84 bits/cycle
 Option 10: Tabular  - 16 bytes | 0xa0b96c51 |  2744.7 MB/s | 5.49 bits/cycle
 Option 12: Hardware - 8 bytes  | 0xa0b96c51 |  8970.4 MB/s | 17.94 bits/cycle
 Option 14: Golden   - AMD      | 0xa0b96c51 | 17186.2 MB/s | 34.37 bits/cycle
 Option 13: Golden   - Intel    | 0xa0b96c51 | 23967.6 MB/s | 47.94 bits/cycle
 Option 99: Naive-Gary S. Brown | 0xe0608c97 |   454.1 MB/s | 0.91 bits/cycle
 Option aa: NotCRC - XOR 1 byte | 0x0000001b | 27354.3 MB/s | 54.71 bits/cycle
 Option ms:  ntdll!RtlCrc32     | 0xbc2c34d3 |  3106.1 MB/s | 6.21 bits/cycle
 Option ms2: RtlComputeCrc32    | 0x1d75653d |   421.5 MB/s | 0.84 bits/cycle
--------------------------------|------------|---------------------------------
````
2697v2 2S 1066 24LRDIMM ht off
````
--------------------------------|------------|---------------------------------
 Option                         | Result     | Performance
--------------------------------|------------|---------------------------------
 Option 1:  Naive    - CF Jump  | 0xa0b96c51 |    36.0 MB/s | 0.07 bits/cycle
 Option 2:  Naive    - Mul Mask | 0xa0b96c51 |    67.4 MB/s | 0.13 bits/cycle
 Option 3:  Naive    - Bit Mask | 0xa0b96c51 |    83.8 MB/s | 0.17 bits/cycle
 Option 5:  Naive    - CPP      | 0xa0b96c51 |    94.5 MB/s | 0.19 bits/cycle
 Option 4:  Naive    - Cmove    | 0xa0b96c51 |    90.6 MB/s | 0.18 bits/cycle
 Option 6:  Tabular  - 1 byte   | 0xa0b96c51 |   420.6 MB/s | 0.84 bits/cycle
 Option 7:  Tabular  - 2 bytes  | 0xa0b96c51 |   558.4 MB/s | 1.12 bits/cycle
 Option 11: Hardware - 1 byte   | 0xa0b96c51 |   996.6 MB/s | 1.99 bits/cycle
 Option 8:  Tabular  - 4 bytes  | 0xa0b96c51 |   874.1 MB/s | 1.75 bits/cycle
 Option 9:  Tabular  - 8 bytes  | 0xa0b96c51 |  1669.4 MB/s | 3.34 bits/cycle
 Option 10: Tabular  - 16 bytes | 0xa0b96c51 |  2376.6 MB/s | 4.75 bits/cycle
 Option 12: Hardware - 8 bytes  | 0xa0b96c51 |  7970.2 MB/s | 15.94 bits/cycle
 Option 14: Golden   - AMD      | 0xa0b96c51 | 15195.9 MB/s | 30.39 bits/cycle
 Option 13: Golden   - Intel    | 0xa0b96c51 | 20992.3 MB/s | 41.98 bits/cycle
 Option 99: Naive-Gary S. Brown | 0xe0608c97 |   407.1 MB/s | 0.81 bits/cycle
 Option aa: NotCRC - XOR 1 byte | 0x0000001b | 22369.4 MB/s | 44.74 bits/cycle
 Option ms:  ntdll!RtlCrc32     | 0xbc2c34d3 |  2980.6 MB/s | 5.96 bits/cycle
 Option ms2: RtlComputeCrc32    | 0x1d75653d |   387.0 MB/s | 0.77 bits/cycle
--------------------------------|------------|---------------------------------
````
ARMv8 (64-bit) Family 8 Model D4B Revision   0, Qualcomm Technologies Inc
````
--------------------------------|------------|---------------------------------
 Option                         | Result     | Performance
--------------------------------|------------|---------------------------------
 Option 5:  Naive    - CPP      | 0xa0b96c51 |   118.5 MB/s | 0.24 bits/cycle
 Option 6:  Tabular  - 1 byte   | 0xa0b96c51 |   372.4 MB/s | 0.74 bits/cycle
 Option 7:  Tabular  - 2 bytes  | 0xa0b96c51 |   728.7 MB/s | 1.46 bits/cycle
 Option 11: Hardware - 1 byte   | 0xa0b96c51 |  2976.0 MB/s | 5.95 bits/cycle
 Option 8:  Tabular  - 4 bytes  | 0xa0b96c51 |  1267.1 MB/s | 2.53 bits/cycle
 Option 9:  Tabular  - 8 bytes  | 0xa0b96c51 |  2107.7 MB/s | 4.22 bits/cycle
 Option 10: Tabular  - 16 bytes | 0xa0b96c51 |  3552.1 MB/s | 7.10 bits/cycle
 Option 12: Hardware - 8 bytes  | 0xa0b96c51 | 15985.6 MB/s | 31.97 bits/cycle
 Option 14: Golden   - AMD      | 0xa0b96c51 | 22364.2 MB/s | 44.73 bits/cycle
 Option 13: Golden   - Intel    | 0xa0b96c51 | 22608.4 MB/s | 45.22 bits/cycle
 Option 99: Naive-Gary S. Brown | 0xe0608c97 |   371.2 MB/s | 0.74 bits/cycle
 Option aa: NotCRC - XOR 1 byte | 0x0000001b |  3963.2 MB/s | 7.93 bits/cycle
 Option ms:  ntdll!RtlCrc32     | 0xbc2c34d3 |  2583.8 MB/s | 5.17 bits/cycle
 Option ms2: RtlComputeCrc32    | 0x1d75653d |   371.2 MB/s | 0.74 bits/cycle
--------------------------------|------------|---------------------------------
````
ARM64EC + ARMv8 (64-bit) Family 8 Model D4B Revision   0, Qualcomm Technologies Inc
````
--------------------------------|------------|---------------------------------
 Option                         | Result     | Performance
--------------------------------|------------|---------------------------------
 Option 5:  Naive    - CPP      | 0xa0b96c51 |   118.3 MB/s | 0.24 bits/cycle
 Option 6:  Tabular  - 1 byte   | 0xa0b96c51 |   369.2 MB/s | 0.74 bits/cycle
 Option 7:  Tabular  - 2 bytes  | 0xa0b96c51 |   727.9 MB/s | 1.46 bits/cycle
 Option 11: Hardware - 1 byte   | 0xa0b96c51 |   111.3 MB/s | 0.22 bits/cycle
 Option 8:  Tabular  - 4 bytes  | 0xa0b96c51 |  1252.6 MB/s | 2.51 bits/cycle
 Option 9:  Tabular  - 8 bytes  | 0xa0b96c51 |  2104.4 MB/s | 4.21 bits/cycle
 Option 10: Tabular  - 16 bytes | 0xa0b96c51 |  3532.5 MB/s | 7.06 bits/cycle
 Option 12: Hardware - 8 bytes  | 0xa0b96c51 |   121.8 MB/s | 0.24 bits/cycle
 Option 14: Golden   - AMD      | 0xa0b96c51 |   138.9 MB/s | 0.28 bits/cycle
 Option 13: Golden   - Intel    | 0xa0b96c51 |   138.8 MB/s | 0.28 bits/cycle
 Option 99: Naive-Gary S. Brown | 0xe0608c97 |   370.5 MB/s | 0.74 bits/cycle
 Option aa: NotCRC - XOR 1 byte | 0x0000001b |  3944.2 MB/s | 7.89 bits/cycle
 Option ms:  ntdll!RtlCrc32     | 0xbc2c34d3 |  2561.3 MB/s | 5.12 bits/cycle
 Option ms2: RtlComputeCrc32    | 0x1d75653d |   371.2 MB/s | 0.74 bits/cycle
 Option aa: naive __crc32d      | 0xe0608c97 | 23456.1 MB/s | 46.91 bits/cycle
 Option aa: naive __crc32cd     | 0xa0b96c51 | 23043.3 MB/s | 46.09 bits/cycle
--------------------------------|------------|---------------------------------
````

MS SQ2
````
--------------------------------|------------|---------------------------------
 Option                         | Result     | Performance
--------------------------------|------------|---------------------------------
 Option 5:  Naive    - CPP      | 0xa0b96c51 |    95.9 MB/s | 0.19 bits/cycle
 Option 6:  Tabular  - 1 byte   | 0xa0b96c51 |   315.7 MB/s | 0.63 bits/cycle
 Option 7:  Tabular  - 2 bytes  | 0xa0b96c51 |   599.2 MB/s | 1.20 bits/cycle
 Option 11: Hardware - 1 byte   | 0xa0b96c51 |  2470.7 MB/s | 4.94 bits/cycle
 Option 8:  Tabular  - 4 bytes  | 0xa0b96c51 |  1005.2 MB/s | 2.01 bits/cycle
 Option 9:  Tabular  - 8 bytes  | 0xa0b96c51 |  1777.6 MB/s | 3.56 bits/cycle
 Option 10: Tabular  - 16 bytes | 0xa0b96c51 |  2351.6 MB/s | 4.70 bits/cycle
 Option 12: Hardware - 8 bytes  | 0xa0b96c51 | 13431.9 MB/s | 26.86 bits/cycle
 Option 14: Golden   - AMD      | 0xa0b96c51 | 17161.6 MB/s | 34.32 bits/cycle
 Option 13: Golden   - Intel    | 0xa0b96c51 | 17767.9 MB/s | 35.54 bits/cycle
 Option 99: Naive-Gary S. Brown | 0xe0608c97 |   317.3 MB/s | 0.63 bits/cycle
 Option aa: NotCRC - XOR 1 byte | 0x0000001b |  2527.0 MB/s | 5.05 bits/cycle
 Option ms:  ntdll!RtlCrc32     | 0xbc2c34d3 |  1830.4 MB/s | 3.66 bits/cycle
 Option ms2: RtlComputeCrc32    | 0x1d75653d |   316.3 MB/s | 0.63 bits/cycle
--------------------------------|------------|---------------------------------
````