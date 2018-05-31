## Clang Changes
## LLVM Changes
### New Optimization Passes

There are two new optimization passes:

1. The “Digest Generation” pass
1. The ”Pruning” pass

### New MC Object Format

A new “-repo” object-file format has been added to the triple.

## New Tools
### repo2obj

Found in https://github.com/SNSystems/llvm-prepo/tree/master/tools/repo2obj, this utility creates an ELF object file from a repository given the pstore database path and a ticket file representing an individual compilation.

### pstore

The family of [pstore tools](https://github.com/SNSystems/pstore/tree/master/tools) includes [pstore-dump](https://github.com/SNSystems/pstore/tree/master/tools/dump) which can be used to inspect the database contents.