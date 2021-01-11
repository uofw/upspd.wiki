# Physical Memory

Start | End | Size | Description |
-----------|------------|----------------------------------|------------|
0×00010000 | 0×00013FFF | 0×00004000 (16 KiB) | Allegrex Scratchpad
0×04000000 | 0×041FFFFF | 0×00200000 (2 MiB) | Ge VRAM
0×08000000 | 0×087FFFFF | 0×00800000 (8 MiB) | Allegrex Kernel memory
0×08800000 | 0×097FFFFF | 0×01800000 (24 MiB) | Allegrex User memory


# RAM Partitions - PSP 1K and PSP N1K

Partition | Start | End | Size | Unknown | Description |
----------|-------|-----|------|---------|-------------|
1 | 0×88000000 | 0×00300000 | 3 MiB | 0xC | Kernel 1
2 | 0×88300000 | 0×00100000 |1 MiB | 0xC | Kernel 2
3 | 0×88400000 | 0×00400000 |4 MiB | 0xF | Kernel 3
4 | 0×08800000 | 0×01800000 |24 MiB | 0xF | User