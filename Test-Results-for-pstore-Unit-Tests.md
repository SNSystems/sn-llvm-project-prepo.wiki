Test the llvm-prepo toolchain using the pstore unit tests. The work invokes:

1. Build llvm-repo/clang-repo toolchain with Debug configuration.
   1. [llvm-prepo](https://github.com/SNSystems/llvm-prepo)(commit: `547050a5f2a54469de5bbddcc8215001c17d0ca0`)
   2. [pstore](https://github.com/SNSystems/pstore) (commit: `606058c761646b8c38388a8fa6bb7503198300e7`)
2. For each pstore unit test target except pstore-broker-unit-tests:
    1. Compile the pstore unit tests targeting the program repository using the above compiler. 
    1. Convert the Repo ticket files to ELF object files using [repo2obj](https://github.com/SNSystems/llvm-prepo/tree/master/tools/repo2obj).
    1. Link the ELF object files to generate an executable ELF file. 
    1. Run the executable file and check the unit tests pass.
    1. Repeat for the remaining unit test targets.
3. clean the build by deleting all ticket files (retain the clang.db database).
4. Repeat step 2 to produce the result for the second time build (note: all fragments are in the database.)

## Debug build of the pstore unit tests

The pstore unit tests have been built and run twice with the compiler switches: `-O0 -fno-exceptions -fno-rtti`.

| Unit Tests | prepo 1st build | prepo 1st run | prepo 2nd build |  prepo 2nd run |
|:----------:|:-------------:|:-------------:|:-------------:|:-------------:|
| pstore-support-unit-tests |  &#10004; |  &#10004;|  &#10004; | &#10004;|
| pstore-core-unit-tests |  &#10004; |  &#10004;|  &#10004; | &#10004;|
| pstore-cmd-util-unit-tests |  &#10004; |  &#10004;|  &#10004; | &#10004;|
| pstore-diff-unit-tests |  &#10004; |  &#10004;|  &#10004; | &#10004;|
| pstore-dump-unit-tests |  &#10004; |  &#10004;|  &#10004; | &#10004;|
| pstore-json-unit-tests |  &#10004; |  &#10004;|  &#10004; | &#10004;|
| pstore-mcrepo-unit-tests |  &#10004; |  &#10004;|  &#10004; | &#10004;|
| pstore-serialize-unit-tests |  &#10004; |  &#10004;|  &#10004; | &#10004;|

## Release build of the pstore unit tests

The pstore unit tests have been built and run twice with the compiler switches: `-O3 -fno-exceptions -fno-rtti`.

| Unit Tests | prepo 1st build | prepo 1st run | prepo 2nd build |  prepo 2nd run |
|:----------:|:-------------:|:-------------:|:-------------:|:-------------:|
| pstore-support-unit-tests |  &#10004; |  &#10004;|  &#10004; | &#10004;|
| pstore-core-unit-tests |  &#10004; |  &#10004;|  &#10004; | &#10004;|
| pstore-cmd-util-unit-tests |  &#10004; |  &#10004;|  &#10004; | &#10004;|
| pstore-diff-unit-tests |  &#10004; |  &#10004;|  &#10004; | &#10004;|
| pstore-dump-unit-tests |  &#10004; |  &#10004;|  &#10004; | &#10004;|
| pstore-json-unit-tests |  &#10004; |  &#10004;|  &#10004; | &#10004;|
| pstore-mcrepo-unit-tests |  &#10004; |  &#10004;|  &#10004; | &#10004;|
| pstore-serialize-unit-tests |  &#10004; |  &#10004;|  &#10004; | &#10004;|