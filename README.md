# Vok test data

The test data of [Vok](https://github.com/vok-sh/vok), stored by content. Each file is named by the SHA-256 of its
bytes. `tests/data.lock` in Vok names the path, hash, size and source of each file, and `bin/vok` fetches the objects
it does not have before a test runs. The files keep the licenses of their sources (named in the lock).
