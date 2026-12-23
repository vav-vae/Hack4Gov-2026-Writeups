# happydog.jpeg — investigation notes

**Bobss** · Steganography · **Unsolved**

I found this image alongside the regional challenge files. I haven’t matched it to an official brief, so I’m using the filename as a working title. The point value and the image’s role in the competition are unconfirmed.

## Is this the same copy?

The photograph shows a small dog leaning out of a car window. Two copies can look identical even if one has been recompressed. Here’s how to check the exact bytes with Python 3 and Pillow.

```python
from pathlib import Path
from hashlib import sha256
from PIL import Image

path = Path("happydog.jpeg")
data = path.read_bytes()
print(len(data), sha256(data).hexdigest())
with Image.open(path) as im:
    print(im.format, im.size)
    print([(name, len(payload)) for name, payload in im.applist])
    print(len(im.getexif()), "comment" in im.info)
print(data[-2:].hex())
```

The copy I checked is an 8,050-byte, 225 × 225 JPEG. Its SHA-256 digest is:

```text
babe065a16f217dddad695138159a7daf4eb06e64cff8192debe1b949ee28868
```

## What the file structure tells us

| Offset in bytes | Finding |
|---:|---|
| 0 | JPEG start marker |
| 2 | APP0 with a 14-byte JFIF payload, the only application segment |
| 609 | Start of the image scan |
| 8,048 | End-of-image marker, occupying the last two bytes |

I found no EXIF entries or JPEG comment. The scan ends at the file boundary, so there’s no extra file appended after the image. That still leaves the image data itself.

## Why I checked two representations

In [M3-y4W](../M3-y4W/README.md), a single color bit formed visible lettering. JPEG introduces a complication. A viewer reconstructs pixels from compressed blocks, so the low bits of the displayed colors and the low bits of the stored coefficients are different data.

I checked the decoded color channels for a readable flag prefix in individual bit planes. I also read the JPEG’s quantized coefficients in scan order and tested parity bits with and without zeros and small coefficients. Neither check produced a recognizable flag.

One detail worth checking when reproducing the second test is the image size. With 4:2:0 sampling, a group covers 16 × 16 pixels. A width of 225 needs **15 groups**, because 14 cover only 224 pixels. The same applies vertically. I decoded 225 groups of six blocks each, or 1,350 blocks in total.

## What remains open

These tests rule out a simple trailer and didn’t reveal a plain flag in the tested layouts. They don’t establish that a message exists. The most useful missing evidence is the original prompt or a competition download record linking this exact file to a challenge.

[Back to the index](../../README.md)
