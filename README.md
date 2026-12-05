# xmrig-q512

XMRig 6.27.0 with one added algorithm, `rx/q512`, for mining [Q512](https://github.com/Q512-Dev/Q512) on your CPU. Stock XMRig can't mine Q512. Made by [Kobold Pool](https://koboldpool.com/q512/). Donate level 0.

## Download

[Latest release](https://github.com/koboldpool/xmrig-q512/releases/latest): Windows (zip) and Linux (tar.gz). Check the files against `SHA256SUMS`.

## Mine

```
xmrig -o q512.koboldpool.com:3880 -u YOUR_Q512_ADDRESS.WORKER -p x -a rx/q512
```

Port 3880 is PPLNS, 3890 is solo. Your address starts with `q51`. Or edit your address into `start.bat` / `start.sh` and run it.

CPU only: GPUs can't mine Q512.

## Source

`rx-q512.patch` is the full change against XMRig v6.27.0 (see `NOTICE`). The release also has the complete patched source. Licence: GPL v3, same as XMRig.
