```
ffmpeg_c_sources += [
   "libavcodec/hevc_filter.c",
   "libavcodec/hevc.c",
   "libavcodec/x86/hevcdsp_init.c",
   "libavcodec/hevc_parser.c",
   "libavcodec/hevc_sei.c",
   "libavcodec/hevc_data.c",
   "libavcodec/hevc_ps.c",
   "libavcodec/hevc_mp4toannexb_bsf.c",
   "libavcodec/hevcpred.c",
   "libavcodec/hevc_parse.c",
   "libavcodec/hevc_cabac.c",
   "libavcodec/hevcdsp.c",
   "libavcodec/hevc_refs.c",
   "libavcodec/hevc_ps_enc.c",
   "libavcodec/hevc_mvs.c",
   "libavformat/hevcdec.c",
   "libavcodec/x86/bswapdsp_init.c",
   "libavcodec/bswapdsp.c"
]

ffmpeg_yasm_sources += [
   "libavcodec/x86/hevc_res_add.asm",
   "libavcodec/x86/hevc_mc.asm",
   "libavcodec/x86/hevc_sao_10bit.asm",
   "libavcodec/x86/hevc_deblock.asm",
   "libavcodec/x86/hevc_idct.asm",
   "libavcodec/x86/bswapdsp.asm",
   "libavcodec/x86/hevc_sao.asm"
]
```
found this list by 
```
$ find . -name 'hevc*.c' |grep -v mips| grep -v arm | grep -v template
$ find . -name 'hevc*.asm' |grep -v mips| grep -v arm
```
and 
```
"libavcodec/x86/bswapdsp_init.c"
"libavcodec/bswapdsp.c"
"libavcodec/x86/bswapdsp.asm"
```