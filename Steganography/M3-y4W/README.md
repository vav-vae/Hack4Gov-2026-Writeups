# M3-y4W

**Bobss** · Hack4Gov 5 Regional Qualifiers 2026 · Steganography · 100 points

> We have a note saying, “cats’ tails tell a lot.” Can you reveal the mystery and find the flag?

The cat’s tail curls around the bottom of the picture. The hidden lettering runs across the middle. What finally made the clue click for me was thinking about the **last bit of a color value**.

Use the original `cat_tail_challenge.png` (2,500 × 2,500 pixels, 1,257,980 bytes). A screenshot or WebP conversion can change those bits and drop the metadata. The following checks use Python 3 and Pillow. Install Pillow with `python -m pip install Pillow` and run the snippets in order from the folder containing the PNG.

## 1. Check the file’s tail

A PNG ends with an IEND chunk. I checked whether someone had appended a message after it.

```python
from pathlib import Path
from PIL import Image
import base64

path = Path("cat_tail_challenge.png")
raw = path.read_bytes()
print(raw.endswith(bytes.fromhex("0000000049454e44ae426082")))
im = Image.open(path)
print(im.size, im.mode, im.info.keys())
```

The first check returns `True`. The last 12 bytes are exactly the standard IEND chunk. The second check reveals a more useful lead, a field named `Comment`.

## 2. Read the comment

```python
comment = im.info["Comment"]
print(comment)
print(base64.b64decode(comment, validate=True).decode("ascii"))
```

The decoded line reads:

```text
deTAIL: Second flag fragment is 't1bbY_Myst3ri0uN1Sm}'
```

The closing brace fits the expected format. I kept the capitalization and digits exactly as written and went looking for the opening brace.

## 3. Look at the last bit of each color

A blue value of 84 is binary `01010100`. A value of 85 is `01010101`. They look almost identical, but their last bits differ. To make that difference visible, display even values as black and odd values as white.

```python
for channel in "RGB":
    values = im.getchannel(channel)
    plane = values.point([255 * (v & 1) for v in range(256)])
    print(channel, plane.getbbox())
    plane.show(title=channel)
```

The blue plane stands out. All its white pixels fit inside the box `(415, 1125, 2107, 1374)`. Zoom in on that horizontal strip and the first fragment reads **`H4G{Me0w_`**. I read the rounded character after the lowercase e as a zero.

This explains why reading consecutive bits as ASCII misses the clue. The bits form the shapes of letters on a two-dimensional canvas. Keeping each pixel in its original position makes the message readable.

<details>
<summary>Reveal the reconstructed flag</summary>

Join the blue-plane text to the decoded comment, keeping the underscore at the end of the first fragment.

```text
H4G{Me0w_t1bbY_Myst3ri0uN1Sm}
```

Reconstructed from the original PNG. I haven’t verified the submission against the competition scoreboard.

</details>

---

Shared with DICT permission after challenge retirement. [Back to the challenge index](../../README.md)
