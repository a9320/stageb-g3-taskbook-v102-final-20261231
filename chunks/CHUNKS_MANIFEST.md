# CHUNKS_MANIFEST · givegpt.rar · base64 分块（7 块）

**目标文件**：`givegpt.rar`，41177 字节，SHA-256 `678d04c3cdfac38937b09511b66435b6e4cc75dc304f61c41b550a0dd05188f9`。
**拼法**：按 part01 → part07 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 54904 个字符的 base64 串；`base64.b64decode(...)` 后应为 41177 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `e37f3121801c150880d64037512c56090518242d6ee18a711547d036a452873f` | 6000 | `55f91a3e30f5e391596525b6001a6ae20b217d3396841aad654c35d812d905f9` |
| `part02.txt` | 8000 | `8cd128c5bb171172694589a6ce919189127cff5bd37023095976f3700089324e` | 6000 | `1ab1c28dd3f7677518a1a910eb4a2e88d74875ae6664ac8475f634d3070ed6e5` |
| `part03.txt` | 8000 | `e09bb69e3821eacd24187589a9fb4e5d8415662dc22f9aed3a1d6f1004610487` | 6000 | `5b65c60cccaca8e0819bf3b9b943c4001144383bde94f1302bada308177ce3f3` |
| `part04.txt` | 8000 | `6a660275e7d37cb67fe2b6317bd2e6f4b5a79abae50d6393f834557acff8f00a` | 6000 | `aa6fb5bf7317a85326713605289153cb08cb7ab46f25179d2b619d2bc2b44728` |
| `part05.txt` | 8000 | `8a29f5a9248ea6ae99f752a4d010e10760b6b071126df7bac70e9958607c36ca` | 6000 | `69542fcd4bf248beace14c44a72cdc86352b5cbbc5acdb2f63abc6212e598e10` |
| `part06.txt` | 8000 | `1e0dd7d2dce483e3be5a73a76e3a7ab82434340febd842f202d1aa7a6e710ce8` | 6000 | `8c400ce90bc64c4517969a474d33723584a105cffb09440648cc701b6b837c53` |
| `part07.txt` | 6904 | `b0e61adddf2836f661df0be5fa688929a7b1f7011f5531ff0c1dd7bd18e4ac25` | 5177 | `327a22b8a101928a16b977006c1848cc05b7965c3c9592c383b4414ce46e0926` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "e37f3121801c150880d64037512c56090518242d6ee18a711547d036a452873f", "decoded_bytes": 6000, "decoded_sha256": "55f91a3e30f5e391596525b6001a6ae20b217d3396841aad654c35d812d905f9"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "8cd128c5bb171172694589a6ce919189127cff5bd37023095976f3700089324e", "decoded_bytes": 6000, "decoded_sha256": "1ab1c28dd3f7677518a1a910eb4a2e88d74875ae6664ac8475f634d3070ed6e5"}, {"part": "part03.txt", "chars": 8000, "text_sha256": "e09bb69e3821eacd24187589a9fb4e5d8415662dc22f9aed3a1d6f1004610487", "decoded_bytes": 6000, "decoded_sha256": "5b65c60cccaca8e0819bf3b9b943c4001144383bde94f1302bada308177ce3f3"}, {"part": "part04.txt", "chars": 8000, "text_sha256": "6a660275e7d37cb67fe2b6317bd2e6f4b5a79abae50d6393f834557acff8f00a", "decoded_bytes": 6000, "decoded_sha256": "aa6fb5bf7317a85326713605289153cb08cb7ab46f25179d2b619d2bc2b44728"}, {"part": "part05.txt", "chars": 8000, "text_sha256": "8a29f5a9248ea6ae99f752a4d010e10760b6b071126df7bac70e9958607c36ca", "decoded_bytes": 6000, "decoded_sha256": "69542fcd4bf248beace14c44a72cdc86352b5cbbc5acdb2f63abc6212e598e10"}, {"part": "part06.txt", "chars": 8000, "text_sha256": "1e0dd7d2dce483e3be5a73a76e3a7ab82434340febd842f202d1aa7a6e710ce8", "decoded_bytes": 6000, "decoded_sha256": "8c400ce90bc64c4517969a474d33723584a105cffb09440648cc701b6b837c53"}, {"part": "part07.txt", "chars": 6904, "text_sha256": "b0e61adddf2836f661df0be5fa688929a7b1f7011f5531ff0c1dd7bd18e4ac25", "decoded_bytes": 5177, "decoded_sha256": "327a22b8a101928a16b977006c1848cc05b7965c3c9592c383b4414ce46e0926"}]
```

