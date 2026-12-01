# TheLongDark_Save_Unpack

A Python-based utility notebook for unpacking, splitting, editing, and repacking save files for *The Long Dark*. \r
By combining Base64 encoding/decoding with LZF compression/decompression, this tool converts binary game saves into readable JSON/plain-text segments and allows lossless repacking after modification.

---

## Features

* **Save Unpacking**: Converts raw binary save files (e.g., `sandbox1`) via Base64 and LZF decompression into an outer plain-text structure.
* **Segment Splitting**: Extracts internal `"key":"value"` pairs (such as region data like `RiverValleyRegion`, player stats, etc.) into individual `.txt` files using regex matching without altering raw formatting.
* **Pure-Python LZF Implementation**: The `Decode_20261201` and `encode_20261201` sections feature pure-Python LZF compression and decompression algorithms (no external C dependencies required) to decode and re-encode individual split segments.

<img width="1167" height="846" alt="image" src="https://github.com/user-attachments/assets/5857807e-6354-47d1-ada6-aa2dcab49b28" />
