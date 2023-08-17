# Terminology
*See https://forum.duplicacy.com/t/about-duplicacy-nomenclature/2514 for more details.*

**`repository`**: The folder where your source files live.

**`snapshot ID`**: A name used to identify a repository.

**`storage`**: Destination where backups will be saved.

**`revision`**: A snapshot of the current files, created each time a backup is performed.

# File formats
## General
With the exception of the config, most encrypted files will have a `duplicacy\x00` header followed by the AES-256-GCM ciphertext. The key varies and is derived using one of the keys given in the config and a "derivation" input, usually the file's hash or path.

Once decrypted, there is also a decompression step. Files will have an `LZ4 ` (note the space) header and are compressed in LZ4 block format, with the uncompressed size prepended as a u32.

## Config
### Header (for encrypted files)
For encrypted files, the config header provides the parameters for PBKDF2(SHA-256) to derive the actual encryption key.
The header begins with `duplicacy` followed by a version byte. If the version byte is `0` then a static salt of `duplicacy` and `16384` iterations are assumed. If the version is `1`, then a random 32-byte salt and iterations as a u32 will follow.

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

```json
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

```json
"chunk-seed": "6475706c6963616379",
"hash-key": "6475706c6963616379",
"id-key": "6475706c6963616379",
"chunk-key": "",
"file-key": "",
```

The keys in combination with a *derivation* parameter are fed to Blake2b-256, see the table below for details on specific keys.

| Key | Derivation | Output |
| --- | --- | --- |
| `id-key` | stored chunk hash | actual on-disk filename |
| `chunk-key` | stored chunk hash | chunk decryption key |
| `file-key` | relative revision path (e.g. `snapshots/test/1`) | revision decryption key |

## Snapshots

Snapshots are stored under `/snapshots`, with each folder storing the revisions for a snapshot ID. For example, two snapshots `foo` and `bar` with 2 revisions each would be:
```
/snapshots/
    foo/
        1
        2
    bar/
        1
        2
```

Each revision file contains:
```json
{
    "version": 1,
    "id": "foo",
    "revision": 1,
    "options": "-hash",
    "tag": "",
    "start_time": 1687446292,
    "end_time": 1687446292,
    "file_size": 31,
    "number_of_files": 2,
    "files": [
        "a60714f98e1fb059560d1c9443a411b85b3e54d70157f254f0182496e0c782a8"
    ],
    "chunks": [
        "4d6c694aaeb65af3ba8a1af7eca9d905cb1d91d87f307b4e347c606b3d49c5fa"
    ],
    "lengths": [
        "41035d94a57d50c12dfc05af722c3cb7487dbedb30b6d9a3fe3f1da900c10636"
    ]
}
```

`files` chunks store file metadata; `chunks` references index chunks that hold a reference to all the relevant data chunks.
## File chunks

These contain a series of MessagePack-encoded *entries* listed sequentially in the file. Although it uses msgpack encoding, there is no array marker present at the start of the file, so entries are just read until the file is empty.

### Entry

The easiest way to describe this format is to represent it as a structure, because effectively each field of this struct is read & written sequentially to the file with no framing. Instead of reading an `Entry`, you would read a string, followed an integer, etc. 

```rust
struct Entry {
    path: String,
    size: i64,
    time: i64,
    mode: i64,
    link: String,
    hash: Vec<u8>,

    uid: i32,
    gid: i32,

    start_chunk: i32,
    start_offset: i32,
    end_chunk: i32,
    end_offset: i32,

    number_of_attributes: i32,
    attributes: HashMap<String, Vec<u8>>,
}
```
*Rust types used here but they should be self-explanatory.*

## Index chunks

Contains an array that reference data chunks.

```json
["09c86c715759717d11b36740cd5e638bad3b65832274811482b01931fef79267"]
```

## Data chunks

Contains the raw bytes that make up the files.

## Length chunks

Contains the file size of chunks.

```json
[31]
```

# Extracting files

Getting data out involves building a list of all the data chunks referenced by the index chunks, then using `start_chunk`, `start_offset`, `end_chunk`, `end_offset` from `entry` to reconstruct the file.

