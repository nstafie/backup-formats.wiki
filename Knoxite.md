# File formats
## Note
By default, knoxite uses Go's `encoding/gob` binary format to encode the data found within the files. As Rust lacks a proper `gob` deserializer, knoxite has been modified to use JSON instead. As both are self-describing formats, this was a simple change. JSON also serves to better illustrate the contents of each file, so it will be used throughout this page.
## Structure
```
/chunks
	/ab/cd/abcdefgh...
	/12/34/12345678...
	/index
/snapshots
	/12abc345
repository.knoxite
```

## Encryption / compression
All files are encrypted with AES-256-CFB. The chunk index and snapshots are compressed with the [xz](https://tukaani.org/xz/) format, all other files (including chunks!) are uncompressed.

## Config
The config lives in a file named `repository.knoxite` and is encrypted with a key and IV derived from `SHA256(password)`, where the key is the entire hash and the IV is the first 16 bytes of the same hash.

```python
hash = sha256(password)
key = hash
iv = hash[:16]
```

Once decrypted, the config contains the following information:

```json
{
    "version": 4,
    "volumes": [
        {
            "id": "90c2d113",
            "name": "backups",
            "description": "",
            "snapshots": [
                "89acb133"
            ]
        }
    ],
    "paths": [
        "/tmp/knoxite/repo"
    ],
    "key": "tjuDXCxojAwiFV-fZOC6BrZH9ZZVFMMQ0tYPNDe5HnE="
}
```

Of note is the key, although it appears to be base64, it is never actually decoded - instead it is passed **AS IS** to SHA256, from which the master key and IV are derived as shown above.
## Index
```json
{
    "chunks": {
        "1dba2906eb27f67ca243f5c9c6df88502c751355f0aa73ee1afb03a7fdae39db": {
            "hash": "1dba2906eb27f67ca243f5c9c6df88502c751355f0aa73ee1afb03a7fdae39db",
            "data_parts": 1,
            "parity_parts": 0,
            "size": 12,
            "snapshots": [
                "89acb133"
            ]
        },
        "5ec403a0382226e2badecfcf18032faa5afd8c3d2642ed99ddb2cba91012ea3e": {
            "hash": "5ec403a0382226e2badecfcf18032faa5afd8c3d2642ed99ddb2cba91012ea3e",
            "data_parts": 1,
            "parity_parts": 0,
            "size": 19,
            "snapshots": [
                "89acb133"
            ]
        }
    }
}
```

## Snapshot
```json
{
    "id": "89acb133",
    "date": "2023-05-15T11:17:28.862183+01:00",
    "description": "a simple backup",
    "stats": {
        "files": 2,
        "dirs": 1,
        "symlinks": 0,
        "size": 31,
        "storage_size": 31,
        "transferred": 31,
        "errors": 0
    },
    "archives": {
        "/tmp/simple": {
            "path": "/tmp/simple",
            "mode": 2147484141,
            "mod_time": 1682007567,
            "size": 0,
            "storage_size": 0,
            "uid": 501,
            "gid": 20,
            "encrypted": 0,
            "compressed": 0,
            "type": 1
        },
        "/tmp/simple/bye.txt": {
            "path": "/tmp/simple/bye.txt",
            "mode": 420,
            "mod_time": 1682007578,
            "size": 19,
            "storage_size": 19,
            "uid": 501,
            "gid": 20,
            "chunks": [
                {
                    "data": [],
                    "data_parts": 1,
                    "parity_parts": 0,
                    "original_size": 19,
                    "size": 19,
                    "decrypted_hash": "ba555b9b49f0f741011c6d43bd435484777c5bfeaf4dfe5b514ed456e4f90e4a",
                    "hash": "5ec403a0382226e2badecfcf18032faa5afd8c3d2642ed99ddb2cba91012ea3e",
                    "num": 0
                }
            ],
            "encrypted": 1,
            "compressed": 0,
            "type": 0
        },
        "/tmp/simple/hello.txt": {
            "path": "/tmp/simple/hello.txt",
            "mode": 420,
            "mod_time": 1674325549,
            "size": 12,
            "storage_size": 12,
            "uid": 501,
            "gid": 20,
            "chunks": [
                {
                    "data": [],
                    "data_parts": 1,
                    "parity_parts": 0,
                    "original_size": 12,
                    "size": 12,
                    "decrypted_hash": "e7bf2d570e81e1c3a32e35e4f3973b1970828d692c9940a1b2b75645870a7857",
                    "hash": "1dba2906eb27f67ca243f5c9c6df88502c751355f0aa73ee1afb03a7fdae39db",
                    "num": 0
                }
            ],
            "encrypted": 1,
            "compressed": 0,
            "type": 0
        }
    }
}
```

## Chunks
Chunk files contain purely the raw bytes necessary to reconstruct the file.