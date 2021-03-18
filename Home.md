
For me i've had to lower the default (auto) clock to 187.5kHz so my blank devices that come with fuse for RC clock could get programmed.
Easy fix on isp.c line 31 change to "option = USBASP_ISP_SCK_187_5".