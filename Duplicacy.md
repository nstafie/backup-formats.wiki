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





