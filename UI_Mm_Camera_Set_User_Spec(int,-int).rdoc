This function seems to be setting various parameters having to do with photo/movie capture

arg1 parameter number
arg2 parameter value

Known parameter numbers
0x113 = high iso NR [0-3]
0x114 = long exposure NR [0,1]
0x108 = color space adobe=1, sRGB=0
0x216 = raw compression [0=lossless, 1=normal]
0xd1 = iso [0=auto, 1=100, 6=3200, 8=12800, 9=25600]
0x12a = oled color [0=off, 1=on]

upon recording startup (press rec button), the following parameters are set:
0xe3 =3
0x201 =1
0xf1 =1
0x10d =0
0x1f1 =7
0xe4 =1
0x115 =0
0xd2 =0
0xc9 =0f
0x1d4 =0
0xf6 =0
0x10d =0

Upon recording stop, the following are set:
0xe3 =3
0x201 =1
0xf1 =0
0x10d =0
0x1f1 =3
0xe4 =1
0x115 =0
0xd2 =0
0xc9 =0f
0x1d4 =0
0xf6 =0
0xee =0
0xf4 =1
