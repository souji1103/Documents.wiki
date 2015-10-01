### デバッグ方法

USBポートに繋いでも反応しないので同一ネットワークに存在させた状態で以下の操作をする
```
C:\Users\souji1103\AppData\Local\Android\sdk\platform-tools>SET ADBHOST=172.20.10.9
C:\Users\souji1103\AppData\Local\Android\sdk\platform-tools>adb kill-server
C:\Users\souji1103\AppData\Local\Android\sdk\platform-tools>adb start-server
* daemon not running. starting it now on port 5037 *
* daemon started successfully *
```

PCの状態を元に戻す場合にはADBHOSTを消してやる
```
C:\Users\souji1103\AppData\Local\Android\sdk\platform-tools>SET ADBHOST=
C:\Users\souji1103\AppData\Local\Android\sdk\platform-tools>adb kill-server
C:\Users\souji1103\AppData\Local\Android\sdk\platform-tools>adb start-server
```

### android.os.Build

| key | value |
|---|---|
| MODEL | BRAVIA 4K 2015 |
| DEVICE | SVP-DTV15 |
| HARDWARE | mt5890 |

### 対応コーデック
```
0 : 0:OMX.google.mp3.decoder : Decoder : audio/mpeg
1 : 0:OMX.google.amrnb.decoder : Decoder : audio/3gpp
2 : 0:OMX.google.amrwb.decoder : Decoder : audio/amr-wb
3 : 0:OMX.google.aac.decoder : Decoder : audio/mp4a-latm
4 : 0:OMX.google.g711.alaw.decoder : Decoder : audio/g711-alaw
5 : 0:OMX.google.g711.mlaw.decoder : Decoder : audio/g711-mlaw
6 : 0:OMX.google.vorbis.decoder : Decoder : audio/vorbis
7 : 0:OMX.google.opus.decoder : Decoder : audio/opus
8 : 0:OMX.google.raw.decoder : Decoder : audio/raw
9 : 0:OMX.google.aac.encoder : Encoder : audio/mp4a-latm
10 : 0:OMX.google.amrnb.encoder : Encoder : audio/3gpp
11 : 0:OMX.google.amrwb.encoder : Encoder : audio/amr-wb
12 : 0:OMX.google.flac.encoder : Encoder : audio/flac
13 : 0:OMX.MTK.AUDIO.DECODER.DSPMP3 : Decoder : audio/mpeg
14 : 0:OMX.MTK.AUDIO.DECODER.DSPAC3 : Decoder : audio/ac3
14 : 1:OMX.MTK.AUDIO.DECODER.DSPAC3 : Decoder : audio/eac3
15 : 0:OMX.MTK.AUDIO.DECODER.DSPAAC : Decoder : audio/mp4a-latm
16 : 0:OMX.MTK.AUDIO.DECODER.DSPWMA : Decoder : audio/x-ms-wma
16 : 1:OMX.MTK.AUDIO.DECODER.DSPWMA : Decoder : audio/x-ms-wmapro
17 : 0:OMX.MTK.AUDIO.DECODER.DSPDTS : Decoder : audio/x-dts
18 : 0:OMX.MTK.AUDIO.DECODER.DSPVORBIS : Decoder : audio/vorbis
19 : 0:OMX.MTK.AUDIO.DECODER.DSPAMRNB : Decoder : audio/3gpp
20 : 0:OMX.MTK.AUDIO.DECODER.DSPAMRWB : Decoder : audio/amr-wb
21 : 0:OMX.MTK.AUDIO.DECODER.DSPLPCM : Decoder : audio/x-adpcm-ms
22 : 0:OMX.MTK.AUDIO.DECODER.DSPMP1 : Decoder : audio/mpeg-L1
22 : 1:OMX.MTK.AUDIO.DECODER.DSPMP1 : Decoder : audio/mpeg-L2
23 : 0:OMX.MTK.VIDEO.DECODER.AVC : Decoder : video/avc
24 : 0:OMX.MTK.VIDEO.DECODER.MPEG2 : Decoder : video/mpeg2
25 : 0:OMX.MTK.VIDEO.DECODER.MPEG4 : Decoder : video/mp4v-es
26 : 0:OMX.MTK.VIDEO.DECODER.H263 : Decoder : video/3gpp
27 : 0:OMX.MTK.VIDEO.DECODER.VP8 : Decoder : video/x-vnd.on2.vp8
28 : 0:OMX.MTK.VIDEO.DECODER.VP9 : Decoder : video/x-vnd.on2.vp9
29 : 0:OMX.MTK.VIDEO.DECODER.VC1 : Decoder : video/x-ms-wmv
30 : 0:OMX.MTK.VIDEO.DECODER.VP6 : Decoder : video/x-vp6
31 : 0:OMX.MTK.VIDEO.DECODER.MJPEG : Decoder : video/mjpeg
32 : 0:OMX.MTK.VIDEO.DECODER.HEVC : Decoder : video/hevc
33 : 0:OMX.MTK.VIDEO.ENCODER.AVC : Encoder : video/avc
34 : 0:OMX.google.mpeg4.decoder : Decoder : video/mp4v-es
35 : 0:OMX.google.h263.decoder : Decoder : video/3gpp
36 : 0:OMX.google.h264.decoder : Decoder : video/avc
37 : 0:OMX.google.hevc.decoder : Decoder : video/hevc
38 : 0:OMX.google.vp8.decoder : Decoder : video/x-vnd.on2.vp8
39 : 0:OMX.google.vp9.decoder : Decoder : video/x-vnd.on2.vp9
40 : 0:OMX.google.h263.encoder : Encoder : video/3gpp
41 : 0:OMX.google.h264.encoder : Encoder : video/avc
42 : 0:OMX.google.mpeg4.encoder : Encoder : video/mp4v-es
43 : 0:OMX.google.vp8.encoder : Encoder : video/x-vnd.on2.vp8
```

出力方法
```
MediaCodecList mediaCodecList = new MediaCodecList(MediaCodecList.REGULAR_CODECS);
MediaCodecInfo[] codecInfos = mediaCodecList.getCodecInfos();
for (int i = 0; i < codecInfos.length; i++) {
    MediaCodecInfo codecInfo = codecInfos[i];
    String[] codecTypes = codecInfo.getSupportedTypes();
    for (int j = 0; j < codecTypes.length; j++) {
        Log.d("bravia_test", String.valueOf(i) + " : " + String.valueOf(j) + ":" + codecInfo.getName() + " : " + (codecInfo.isEncoder() ? "Encoder" : "Decoder") + " : " +codecTypes[j]);
    }
}
```