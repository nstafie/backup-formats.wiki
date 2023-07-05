# Terminology
*See https://forum.duplicacy.com/t/about-duplicacy-nomenclature/2514 for more details.*

**`repository`**: The folder where your source files live.

**`snapshot-id`**: A name used to identify a repository.

**`storage`**: Destination where backups will be saved.

**`revision`**: A snapshot of the current files, created each time a backup is performed.

# File formats
## Config
### Header (for encrypted files)
For encrypted files, the config header provides the parameters for PBKDF2(SHA-256) to derive the actual encryption key.
The header begins with `duplicacy` followed by a version byte. If the version byte is `0` then a static salt of `duplicacy` and `16384` iterations are assumed. If the version is `1`, then a random 32-byte salt and iterations as a 32-bit integer will follow.

Header version 0:
|Bytes|Field|Description|
|---|---|---|
|9|Magic bytes|`duplicacy`|
|1|Version|0 or 1|

Additionally for version 1:
|Bytes|Field|Description|
|---|---|---|
|32|Salt|Randomly generated salt|
|4|Iterations|Number of iterations|

### Contents

```
{
    "compression-level": 100,
    "average-chunk-size": 4194304,
    "max-chunk-size": 16777216,
    "min-chunk-size": 1048576,
    "fixed-nesting": true,
    "DataShards": 0,
    "ParityShards": 0,
    "chunk-seed": "789d805f82b18d81e8862f3303ca2cc68fd8f824854fa6d744b8dafd56ed198c",
    "hash-key": "9ea2afbade88b83bacd4b8f64b0c189c3df2bbb9f81667ad220989b35f9d8ba4",
    "id-key": "43bae64a08774f906b48a68f4126c8cb88a1cad83b108a4cdc8287857e7b0edd",
    "chunk-key": "d4065867e0c0e0241a48578fa58a506f1677260fc95b6b0c044af72e799da115",
    "file-key": "c5fa9c3ec704427a1f32df925e3f0fd43d3a5132c363479a82c545b4d1f47950",
    "rsa-public-key": ""
}
```
For unencrypted files, some keys will be set to `duplicacy` in ASCII and others will be left blank.

```
"chunk-seed": "6475706c6963616379",
"hash-key": "6475706c6963616379",
"id-key": "6475706c6963616379",
"chunk-key": "",
"file-key": "",
```


