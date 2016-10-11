Welcome to the getting-to-know-libusb wiki!

- [[Hexdump]]
- [[Device details]]
- [[Working code]]

### Steps 

1. capture audio using libusb-1.0
1. add wav header: `ffmpeg -f s16le -ac 2 -ar 48000 -i raw.pcm wav.wav`
1. play audio: `vlc wav.wav`

## Edirol UA-25 settings

```
#define VID 0x0582
#define PID 0x0073
#define EPT 0x82 /* IN endpoint */
#define ITF 2 /* interface */
int alts_i = 1; /* alternate setting */

transfer->endpoint = EPT;
```

- phantom power on
- advanced off