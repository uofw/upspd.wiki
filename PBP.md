# Header

Offset | Type | Description
-------|------|------------
0x0000 | char[4] | Signature, always ( '\0', 'P', 'B', 'P' )
0x0004 | uint32 | Version, usually 0x0100
0x0008 | uint32 | PARAM.SFO offset
0x000C | uint32 | ICON0.PNG offset
0x0010 | uint32 | ICON1.PMF offset
0x0014 | uint32 | PIC0.PNG offset
0x0018 | uint32 | PIC1.PNG offset
0x001C | uint32 | SND0.AT3 offset
0x0020 | uint32 | DATA.PSP offset
0x0024 | uint32 | DATA.PSAR offset