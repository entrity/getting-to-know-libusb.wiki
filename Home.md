Welcome to the getting-to-know-libusb wiki!

- [[Hexdump]]
- [[Device details]]
- [[Working code]]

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