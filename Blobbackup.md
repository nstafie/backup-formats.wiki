*See https://github.com/Blobbackup/Blobbackup/blob/dev/original/docs/docs/format.md for more information.*
# File format
## Structure
```
/chunks
	/ab12c3d4ef...
/keys
	/key-salt
	/master-key
	/sha-key
/snapshots
	/2023-08-17-14-05-15
```

Blobbackup doesn't generate a configuration file inside the repository.
## Encryption & keys
Files are encrypted with AES-256-GCM.

**NOTE**: The client is written in Python and uses `PyCryptodome`, which defaults to a 16-byte nonce instead of the more common 12-bytes.

`key-salt` is read as is and used as a salt for the `scrypt` kdf (with parameters `log_n = 14`, `r = 8`, `p = 1`, `len = 32`).
The derived key is then used to decrypt both `master-key` and `sha-key`. `master-key` is then used to decrypt all further files.

`sha-key` is used as the key for HMAC when generating chunk IDs, but it's not relevant to decoding.
## Compression
Chunks and snapshots are also compressed using `zstd` and its stream/frame format (as opposed to individual blocks).
## Snapshot
```json
{
    "data_format_version": 1,
    "snapshot": {
        "/": {
            "type": "dir",
            "mtime": 1686823709.0
        },
        "/tmp": {
            "type": "dir",
            "mtime": 1689509917.4791036
        },
        "/tmp/blobbackup": {
            "type": "dir",
            "mtime": 1691985780.7891939
        },
        "/tmp/blobbackup/simple": {
            "type": "dir",
            "mtime": 1682007567.2367442
        },
        "/tmp/blobbackup/simple/bye.txt": {
            "type": "file",
            "mtime": 1691984098.5823228,
            "range": [
                0,
                0,
                0,
                19
            ]
        },
        "/tmp/blobbackup/simple/hello.txt": {
            "type": "file",
            "mtime": 1691984098.5824592,
            "range": [
                0,
                19,
                0,
                31
            ]
        }
    },
    "chunks": [
        "b57431a1061ca1c9bb980ed6c8d1fae46961582ccd34c08119e154ff5b526959"
    ]
}
```