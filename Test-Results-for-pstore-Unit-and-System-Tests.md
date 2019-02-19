Test the llvm-prepo toolchain using the pstore unit and system tests. The work invokes:
1. Build llvm-repo/clang-repo toolchain with Debug configuration.
   1. [llvm-prepo](https://github.com/SNSystems/llvm-prepo)(commit: `547050a5f2a54469de5bbddcc8215001c17d0ca0`)
   2. [pstore](https://github.com/SNSystems/pstore) (commit: `606058c761646b8c38388a8fa6bb7503198300e7`)
2. For each pstore unit test target except pstore-broker-unit-tests:
    1. Compile the pstore unit tests targeting the program repository using the above compiler. 
    1. Convert the Repo ticket files to ELF object files using [repo2obj](https://github.com/SNSystems/llvm-project-prepo/tree/master/tools/repo2obj).
    1. Link the ELF object files to generate an executable ELF file. 
    1. Run the executable file and check the unit tests pass.
    1. Repeat for the remaining unit test targets.
3. clean the build by deleting all ticket files (retain the clang.db database).
4. Repeat step 2 to produce the result for the second time build (note: all fragments are in the database.)

## The pstore unit tests
The pstore unit tests have been built and run twice with `debug` and `release` configuration.

### Debug build
Compiler switches: `-O0 -fno-exceptions -fno-rtti`.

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

### Release build
Compiler switches: `-O3 -fno-exceptions -fno-rtti`.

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


## The pstore system tests (enabled pstore examples)
The pstore system tests have been built and run twice with `debug` and `release` configuration.
1. Unsupported Tests: `broker/broker1.test` and `broker/broker_kill.test`.
2. Expected Failures: `bad/empty.test`, `index/dump_missing_file.test` and `index/read_missing_file.test`.
3. Other tests are expected to pass.

### Debug build
Compiler switches: `-O0 -fno-exceptions -fno-rtti`

| System Tests | prepo 1st build | prepo 1st run | prepo 2nd build |  prepo 2nd run |
|:----------:|:-------------:|:-------------:|:-------------:|:-------------:|
| bad/empty.test |  &#10004; |  &#10004;|  &#10004; | &#10004;|
| fuzzing/dump_indices.test |  &#10004; |  &#10004;|  &#10004; | &#10004;|
| fuzzing/dump_log.test |  &#10004; |  &#10004;|  &#10004; | &#10004;|     
| fuzzing/dump_header.test |  &#10004; |  &#10004;|  &#10004; | &#10004;|  
| fuzzing/dump_contents.test |  &#10004; |  &#10004;|  &#10004; | &#10004;|
| fuzzing/dump_shared_memory.test |  &#10004; |  &#10004;|  &#10004; | &#10004;|
| fuzzing/write.test |  &#10004; |  &#10004;|  &#10004; | &#10004;|                 
| fuzzing/vacuumd.test |  &#10004; |  &#10004;|  &#10004; | &#10004;|               
| index/name.test |  &#10004; |  &#10004;|  &#10004; | &#10004;|                    
| index/name_and_write.test |  &#10004; |  &#10004;|  &#10004; | &#10004;|          
| index/put1.test |  &#10004; |  &#10004;|  &#10004; | &#10004;|                    
| index/put2.test |  &#10004; |  &#10004;|  &#10004; | &#10004;|                    
| index/put3.test |  &#10004; |  &#10004;|  &#10004; | &#10004;|                    
| index/write.test | &#10004; |  &#10004;|  &#10004; | &#10004;|
| serialize/ex1.t |  &#10004; |  &#10004;|  &#10004; | &#10004;|  			
| serialize/ex2.t |  &#10004; |  &#10004;|  &#10004; | &#10004;| 			
| serialize/istream_reader.t |  &#10004; |  &#10004;|  &#10004; | &#10004;|	
| serialize/nonpod1.t | &#10004; |  &#10004;|  &#10004; | &#10004;| 		
| serialize/nonpod2.t | &#10004; |  &#10004;|  &#10004; | &#10004;|			
| serialize/ostream_writer.t | &#10004; |  &#10004;|  &#10004; | &#10004;| 
| index/large1.test | &#10004; |  &#10004;|  &#10004; | &#10004;|			
| index/large2.test | &#10004; |  &#10004;|  &#10004; | &#10004;|			
| index/hamt_test.test | &#10004; |  &#10004;|  &#10004; | &#10004;|
| bad/empty.test | &#10004; |  &#10004;|  &#10004; | &#10004;|
| index/dump_missing_file.test | &#10004; |  &#10004;|  &#10004; | &#10004;| 
| index/read_missing_file.test | &#10004; |  &#10004;|  &#10004; | &#10004;|

### Release build
Compiler switches: `-O3 -fno-exceptions -fno-rtti`.

| Unit Tests | prepo 1st build | prepo 1st run | prepo 2nd build |  prepo 2nd run |
|:----------:|:-------------:|:-------------:|:-------------:|:-------------:|
| bad/empty.test |  &#10004; |  &#10004;|  &#10004; | &#10004;|
| fuzzing/dump_indices.test |  &#10004; |  &#10004;|  &#10004; | &#10004;|
| fuzzing/dump_log.test |  &#10004; |  &#10004;|  &#10004; | &#10004;|     
| fuzzing/dump_header.test |  &#10004; |  &#10004;|  &#10004; | &#10004;|  
| fuzzing/dump_contents.test |  &#10004; |  &#10004;|  &#10004; | &#10004;|
| fuzzing/dump_shared_memory.test |  &#10004; |  &#10004;|  &#10004; | &#10004;|
| fuzzing/write.test |  &#10004; |  &#10004;|  &#10004; | &#10004;|                 
| fuzzing/vacuumd.test |  &#10004; |  &#10004;|  &#10004; | &#10004;|               
| index/name.test |  &#10004; |  &#10004;|  &#10004; | &#10004;|                    
| index/name_and_write.test |  &#10004; |  &#10004;|  &#10004; | &#10004;|          
| index/put1.test |  &#10004; |  &#10004;|  &#10004; | &#10004;|                    
| index/put2.test |  &#10004; |  &#10004;|  &#10004; | &#10004;|                    
| index/put3.test |  &#10004; |  &#10004;|  &#10004; | &#10004;|                    
| index/write.test | &#10004; |  &#10004;|  &#10004; | &#10004;|
| serialize/ex1.t |  &#10004; |  &#10004;|  &#10004; | &#10004;|  			
| serialize/ex2.t |  &#10004; |  &#10004;|  &#10004; | &#10004;| 			
| serialize/istream_reader.t |  &#10004; |  &#10004;|  &#10004; | &#10004;|	
| serialize/nonpod1.t | &#10004; |  &#10004;|  &#10004; | &#10004;| 		
| serialize/nonpod2.t | &#10004; |  &#10004;|  &#10004; | &#10004;|			
| serialize/ostream_writer.t | &#10004; |  &#10004;|  &#10004; | &#10004;| 
| index/large1.test | &#10004; |  &#10004;|  &#10004; | &#10004;|			
| index/large2.test | &#10004; |  &#10004;|  &#10004; | &#10004;|			
| index/hamt_test.test | &#10004; |  &#10004;|  &#10004; | &#10004;|
| bad/empty.test | &#10004; |  &#10004;|  &#10004; | &#10004;|
| index/dump_missing_file.test | &#10004; |  &#10004;|  &#10004; | &#10004;| 
| index/read_missing_file.test | &#10004; |  &#10004;|  &#10004; | &#10004;|
