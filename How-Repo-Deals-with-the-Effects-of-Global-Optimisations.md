* [Introduction](#introduction)
* [Compile IR without the Existing Repository](#compile-ir-without-the-existing-repository)
    * [IR Code after the RepoMetadataGeneration Pass \(First Time\)](#ir-code-after-the-repometadatageneration-pass-first-time)
    * [IR Code after the RepoPruning Pass \(First Time\)](#ir-code-after-the-repopruning-pass-first-time)
    * [IR Code after the GlobalDCEPass Pass \(First Time\)](#ir-code-after-the-globaldcepass-pass-first-time)
    * [IR Code after the Optimizer \(First Time\)](#ir-code-after-the-optimizer-first-time)
    * [The Ticket File and Fragment after the MC-repo Backend \(First Time\)](#the-ticket-file-and-fragment-after-the-mc-repo-backend-first-time)
* [Compile IR with the Existing Repository](#compile-IR-with-the-existing-repository)
    * [IR Code after the RepoMetadataGeneration Pass \(Second Time\)](#ir-code-after-the-repometadatageneration-pass-second-time)
    * [IR Code after the RepoPruning Pass \(Second Time\)](#ir-code-after-the-repopruning-pass-second-time)
    * [IR Code after the GlobalDCEPass Pass \(Second Time\)](#ir-code-after-the-globaldcepass-pass-second-time)
    * [IR Code after the Optimizer \(Second Time\)](#ir-code-after-the-optimizer-second-time)
    * [The Ticket File and Fragment after the MC-repo Backend \(Second Time\)](#the-ticket-file-and-fragment-after-the-mc-repo-backend-second-time)

# Introduction

The overview of Repo compiling is given in the [Compiling](https://github.com/SNSystems/llvm-project-prepo/wiki/Early-Overview#compiling) . The new repo passes are introduced in the [RepoPasses](https://github.com/SNSystems/llvm-project-prepo/wiki/The-RepoMetadataGeneration-and-RepoPruning-Passes). This page explains how Repo deals with the effects of global optimisations by using a small IR code.

# Compile IR without the Existing Repository

Here’s a trivial example, if there is a file named test.ll:

```IR
$ less test.ll
target triple = "x86_64-pc-linux-gnu-elf"

@.input_str = private unnamed_addr constant [7 x i8] c"hello\0A\00", align 1

declare i32 @printf(i8* nocapture readonly, ...)

define void @test() align 2 {
entry:
  %call = call i32 (i8*, ...) @printf(i8* getelementptr inbounds ([7 x i8], [7 x i8]* @.input_str, i32 0, i32 0))
  ret void
}
```

## IR Code after the RepoMetadataGeneration Pass (First Time)

Two kinds of metadata named `repo.definition` and `RepoDefinition` are introduced into Repo. `repo.definition` is a module metadata, which links all the `RepoDefinition` metadata in the module. A `RepoDefinition` metadata represents repo related information about the functions or variables. The `RepoMetadataGeneration` pass loops over all the functions and variables in the input module. If the function or variable is defined in the input module, a `RepoDefinition` metadata is generated to identify it.

Dump the IR code after the `RepoMetadataGeneration` pass using the `-print-after=prepo` option. In this example, the `RepoDefinition` metadata for the global variable `.input_str` and function `test` are generated.

```
$ rm clang.db
$ opt -S -O3 -mtriple x86_64-pc-linux-gnu-repo -print-after=prepo test.ll -o repo.ll
*** IR Dump After RepoMetadataGenerationPass ***
; ModuleID = 'test.ll'
source_filename = "test.ll"
target triple = "x86_64-pc-linux-gnu-repo"

@.input_str = private unnamed_addr constant [7 x i8] c"hello\0A\00", align 1, !repo_definition !0
declare i32 @printf(i8* nocapture readonly, ...)
define void @test() align 2 !repo_definition !1 {
entry:
  %call = call i32 (i8*, ...) @printf(i8* getelementptr inbounds ([7 x i8], [7 x i8]* @.input_str, i32 0, i32 0))
  ret void
}

!repo.definitions = !{!1, !0}

!0 = !RepoDefinition(name: ".input_str", digest: [16 x i8] c"\89\C8$\E3\87\A5(\E3\A9b7\EE\0A\D1\A5\A5", linkage: private, visibility: default, pruned: false)
!1 = !RepoDefinition(name: "test", digest: [16 x i8] c"\B0\9F\04?zu\EAD^\A9*\08o!\0C\8F", linkage: external, visibility: default, pruned: false)
```

## IR Code after the RepoPruning Pass (First Time)

The `RepoPruning` pass removes unchanged GOs whose definitions already have binary representations in the repository. Since there is no existing repository, the `test` and `.input_str` are not pruned.

Dump the IR code after `RepoMetadataGeneration` pass using the `-print-after=prepo-pruning` option.
```
$ opt -S -O3 -mtriple x86_64-pc-linux-gnu-repo -print-after=prepo-pruning test.ll -o repo.ll
*** IR Dump After RepoPruningPass ***
; ModuleID = 'test.ll'
source_filename = "test.ll"
target triple = "x86_64-pc-linux-gnu-repo"

@.input_str = private unnamed_addr constant [7 x i8] c"hello\0A\00", align 1, !repo_definition !0
declare i32 @printf(i8* nocapture readonly, ...)
define void @test() align 2 !repo_definition !1 {
entry:
  %call = call i32 (i8*, ...) @printf(i8* getelementptr inbounds ([7 x i8], [7 x i8]* @.input_str, i32 0, i32 0))
  ret void
}

!repo.definitions = !{!1, !0}

!0 = !RepoDefinition(name: ".input_str", digest: [16 x i8] c"\00\B8\C9%\81\1D\9D\C3\F9\B4\DD&/\FB\A7\AC", linkage: private, visibility: default, pruned: false)
!1 = !RepoDefinition(name: "test", digest: [16 x i8] c"Kl\AF\1Bl%/\E2\83\D6iU\07n\BF\13", linkage: external, visibility: default, pruned: false)
```

Please note the `digest` values in the `RepoDefinition` are changed since the compiler command line options have been changed.

## IR Code after the GlobalDCEPass Pass (First Time)

The `GlobalDCEPass` pass is inserted after the `RepoPruning` pass. It removed the dead code caused by the pruning. 

Dump the IR code after `RepoMetadataGeneration` pass using the `-print-after=globaldce` option. 
Several IR codes are generated since `globaldce` is added in several places in the opimization passes pipelining. The IR code doesn't change since there is no pruned global objects.

```
opt -S -O3 -mtriple x86_64-pc-linux-gnu-repo -print-after=globaldce test.ll -o repo.ll
*** IR Dump After Dead Global Elimination ***
; ModuleID = 'test.ll'
source_filename = "test.ll"
target triple = "x86_64-pc-linux-gnu-repo"

@.input_str = private unnamed_addr constant [7 x i8] c"hello\0A\00", align 1, !repo_definition !0
declare i32 @printf(i8* nocapture readonly, ...)
define void @test() align 2 !repo_definition !1 {
entry:
  %call = call i32 (i8*, ...) @printf(i8* getelementptr inbounds ([7 x i8], [7 x i8]* @.input_str, i32 0, i32 0))
  ret void
}

!repo.definitions = !{!1, !0}

!0 = !RepoDefinition(name: ".input_str", digest: [16 x i8] c"1\A8\0D&A\A0{\9D\D4\FEM)\F76,\8D", linkage: private, visibility: default, pruned: false)
!1 = !RepoDefinition(name: "test", digest: [16 x i8] c"\B6yC\FF\9D\94\B8]]\A6n\CD\BB\EC\85\B9", linkage: external, visibility: default, pruned: false)

*** IR Dump After Dead Global Elimination ***
:
```

## IR Code after the Optimizer (First Time)

A series of optimization passes are carried out after the `GlobalDCEPass` pass. The generated IR code after the `Optimizer` is shown below.

```
$ less repo.ll
; ModuleID = 'test.ll'
source_filename = "test.ll"
target triple = "x86_64-pc-linux-gnu-repo"

@str = private unnamed_addr constant [6 x i8] c"hello\00", align 1
; Function Attrs: nofree nounwind
define void @test() local_unnamed_addr #0 align 2 !repo_definition !0 {
entry:
  %puts = tail call i32 @puts(i8* nonnull dereferenceable(1) getelementptr inbounds ([6 x i8], [6 x i8]* @str, i64 0, i64 0))
  ret void
}
; Function Attrs: nofree nounwind
declare i32 @puts(i8* nocapture readonly) local_unnamed_addr #0

attributes #0 = { nofree nounwind }

!repo.definitions = !{!0, !1}

!0 = !RepoDefinition(name: "test", digest: [16 x i8] c"Kl\AF\1Bl%/\E2\83\D6iU\07n\BF\13", linkage: external, visibility: default, pruned: false)
!1 = !RepoDefinition(name: ".input_str", digest: [16 x i8] c"\00\B8\C9%\81\1D\9D\C3\F9\B4\DD&/\FB\A7\AC", linkage: private, visibility: default, pruned: false)
```

Several things happen after the Optimizer:
- the new global variable named `str` is generated;
- the global variable `.input_str` is removed.
- The `str` doesn’t have `RepoDefinition` metadata since this is opimization occurs after the `RepoMetadataGeneration` pass.

## The Ticket File and Fragment after the MC-repo Backend (First Time)

The MC-repo backend creates a small ticket file containing a hash digest that corresponds to a key in a repository table whose value is a list of name/digest pairs for each entity produced by that compilation.

Compile the `repo.ll` and dump the ticket file `repo.o`.

```IR
$ llc  -filetype=obj repo.ll -o repo.o
$ repo-ticket-dump repo.o
69c52542c68475303dff4e806c43c7af
$ pstore-dump --compilation=69c52542c68475303dff4e806c43c7af clang.db
---

- file         :
      path : clang.db
      size : 4194304
  compilations :
      - digest      : 69c52542c68475303dff4e806c43c7af
        compilation :
            members :
                - digest     : 13bf6e075569d683e22f256c1baf6c4b
                  fext       : { addr: 352, size: 152 }
                  name       : test
                  linkage    : external
                  visibility : default
                - digest     : 7273d2144b93d50c9c7faacd015b764e
                  fext       : { addr: 544, size: 54 }
                  name       : str.4e765b01cdaa7f9c0cd5934b14d27372
                  linkage    : internal_no_symbol
                  visibility : default
            path    : \\\\?\\E:\\MyWork\\Jira-tasks\\TOOLCHAIN-6239
            triple  : x86_64-pc-linux-gnu-repo
...
```

Dump the fragment of function `test`.
```IR
$ pstore-dump --fragment=13bf6e075569d683e22f256c1baf6c4b clang.db
---

- file      :
      path : clang.db
      size : 4194304
  fragments :
      - digest   : 13bf6e075569d683e22f256c1baf6c4b
        fragment :
            - type     : text
              contents :
                  align   : 16
                  data    :
                      - 0:      movl    $0, %edi
                      - 5:      jmp     0
                  ifixups : [ ]
                  xfixups :
                      - name   : str.4e765b01cdaa7f9c0cd5934b14d27372
                        type   : 10
                        offset : 1
                        addend : 0
                      - name   : puts
                        type   : 4
                        offset : 6
                        addend : 18446744073709551612
            - type     : dependent
              contents :
                  - digest     : 7273d2144b93d50c9c7faacd015b764e
                    fext       : { addr: 544, size: 54 }
                    name       : str.4e765b01cdaa7f9c0cd5934b14d27372
                    linkage    : internal_no_symbol
                    visibility : default
...
```

The `test` function’s fragment has an external fixup to a symbol `str.4e765b01cdaa7f9c0cd5934b14d27372` which is a global variable generated by the optimizer. This new global variable doesn’t have `RepoDefinition` metadata since this is opimization occurs after the `RepoMetadataGeneration` pass. The MC-repo backend will calculate its digest and create a compilation member for the symbol `str.4e765b01cdaa7f9c0cd5934b14d27372`, save it to the repository, and add it to the fragment's dependents. When the function `test` is pruned, the `RepoDefinition` metadata must include `test` itself and its dependent symbol `str.4e765b01cdaa7f9c0cd5934b14d27372`.

The `str` is renamed to `str.4e765b01cdaa7f9c0cd5934b14d27372`. [GO-Renaming](https://github.com/SNSystems/llvm-project-prepo/wiki/GO-Renaming) explains the reason.

# Compile IR with the Existing Repository

Now, the same [test.ll](#compile-ir-without-the-existing-repository) is compiled again with the existing repository.

## IR Code after the RepoMetadataGeneration Pass (Second Time)

Compile the `test.ll` and dump the IR code after the `RepoMetadataGeneration` pass. The IR code is the same as the first time generated [code](#ir-code-after-the-repometadatageneration-pass-first-time). 
```
$ opt -S -O3 -mtriple x86_64-pc-linux-gnu-repo -print-after=prepo test.ll -o repo1.ll
*** IR Dump After RepoMetadataGenerationPass ***
; ModuleID = 'test.ll'
source_filename = "test.ll"
target triple = "x86_64-pc-linux-gnu-repo"

@.input_str = private unnamed_addr constant [7 x i8] c"hello\0A\00", align 1, !repo_definition !0
declare i32 @printf(i8* nocapture readonly, ...)
define void @test() align 2 !repo_definition !1 {
entry:
  %call = call i32 (i8*, ...) @printf(i8* getelementptr inbounds ([7 x i8], [7 x i8]* @.input_str, i32 0, i32 0))
  ret void
}

!repo.definitions = !{!1, !0}

!0 = !RepoDefinition(name: ".input_str", digest: [16 x i8] c"\89\C8$\E3\87\A5(\E3\A9b7\EE\0A\D1\A5\A5", linkage: private, visibility: default, pruned: false)
!1 = !RepoDefinition(name: "test", digest: [16 x i8] c"\B0\9F\04?zu\EAD^\A9*\08o!\0C\8F", linkage: external, visibility: default, pruned: false)
```

## IR Code after the RepoPruning Pass (Second Time)

Dump the IR code after the `RepoPruning` pass. The function `test` is pruned because it exists in the repository. The `test` function has been changed from `definition` to `declaration`. The `pruned` field of its `RepoDefinition` is changed from `false` to `true`. A new `RepoDefinition` for its dependent symbol `str.4e765b01cdaa7f9c0cd5934b14d27372` must be added and included into the `repo.definitions`.

```
$ opt -S -O3 -mtriple x86_64-pc-linux-gnu-repo -print-after=prepo-pruning test.ll -o repo1.ll
*** IR Dump After RepoPruningPass ***
; ModuleID = 'test.ll'
source_filename = "test.ll"
target triple = "x86_64-pc-linux-gnu-repo"

@.input_str = private unnamed_addr constant [7 x i8] c"hello\0A\00", align 1, !repo_definition !0
declare i32 @printf(i8* nocapture readonly, ...)
declare void @test() align 2

!repo.definitions = !{!1, !0, !2}

!0 = !RepoDefinition(name: ".input_str", digest: [16 x i8] c"\00\B8\C9%\81\1D\9D\C3\F9\B4\DD&/\FB\A7\AC", linkage: private, visibility: default, pruned: false)
!1 = !RepoDefinition(name: "test", digest: [16 x i8] c"Kl\AF\1Bl%/\E2\83\D6iU\07n\BF\13", linkage: external, visibility: default, pruned: true)
!2 = !RepoDefinition(name: "str.4e765b01cdaa7f9c0cd5934b14d27372", digest: [16 x i8] c"Nv[\01\CD\AA\7F\9C\0C\D5\93K\14\D2sr", linkage: private, visibility: default, pruned: true)
```

## IR Code after the GlobalDCEPass Pass (Second Time)

Dump the IR code after the `GlobalDCEPass` pass. The global variable `.input_str`  has been removed since it is private variable and is not refernced by any functions or variables.

```
$ opt -S -O3 -mtriple x86_64-pc-linux-gnu-repo -print-after=globaldce test.ll -o repo.ll
*** IR Dump After Dead Global Elimination ***
; ModuleID = 'test.ll'
source_filename = "test.ll"
target triple = "x86_64-pc-linux-gnu-repo"

!repo.definitions = !{!0, !1, !2}

!0 = !RepoDefinition(name: "test", digest: [16 x i8] c"\B6yC\FF\9D\94\B8]]\A6n\CD\BB\EC\85\B9", linkage: external, visibility: default, pruned: true)
!1 = !RepoDefinition(name: ".input_str", digest: [16 x i8] c"1\A8\0D&A\A0{\9D\D4\FEM)\F76,\8D", linkage: private, visibility: default, pruned: false)
!2 = !RepoDefinition(name: "str.4e765b01cdaa7f9c0cd5934b14d27372", digest: [16 x i8] c"Nv[\01\CD\AA\7F\9C\0C\D5\93K\14\D2sr", linkage: private, visibility: default, pruned: true)
```

## IR Code after the Optimizer (Second Time)

The generated IR code after the Optimizer is shown below. There is no functions and variables in the module.

```
$ less repo1.ll
; ModuleID = 'test.ll'
source_filename = "test.ll"
target triple = "x86_64-pc-linux-gnu-repo"

!repo.definitions = !{!0, !1, !2}

!0 = !RepoDefinition(name: "test", digest: [16 x i8] c"Kl\AF\1Bl%/\E2\83\D6iU\07n\BF\13", linkage: external, visibility: default, pruned: true)
!1 = !RepoDefinition(name: ".input_str", digest: [16 x i8] c"\00\B8\C9%\81\1D\9D\C3\F9\B4\DD&/\FB\A7\AC", linkage: private, visibility: default, pruned: false)
!2 = !RepoDefinition(name: "str.4e765b01cdaa7f9c0cd5934b14d27372", digest: [16 x i8] c"Nv[\01\CD\AA\7F\9C\0C\D5\93K\14\D2sr", linkage: private, visibility: default, pruned: true)

```

## The Ticket File and Fragment after the MC-repo Backend (Second Time)

The MC-repo will put all `pruned` functions and variables into the ticket file. In this example, the `test` and `str.4e765b01cdaa7f9c0cd5934b14d27372` are added into the ticket file.

Compile the `repo1.ll` and dump the ticket file `repo1.o`.

```Compilation
$ llc  -filetype=obj repo1.ll -o repo1.o
$ repo-ticket-dump repo1.o
69c52542c68475303dff4e806c43c7af
```
We can see the ticket file `repo1.o` is the same as the ticket file `repo.o`. The repository only contains a single compilation.

```Compilation
$ pstore-dump --all-compilations clang.db
---
- file         :
      path : clang.db
      size : 4194304
  compilations :
      - digest      : 69c52542c68475303dff4e806c43c7af
        compilation :
            members :
                - digest     : 13bf6e075569d683e22f256c1baf6c4b
                  fext       : { addr: 352, size: 152 }
                  name       : test
                  linkage    : external
                  visibility : default
                - digest     : 7273d2144b93d50c9c7faacd015b764e
                  fext       : { addr: 544, size: 54 }
                  name       : str.4e765b01cdaa7f9c0cd5934b14d27372
                  linkage    : internal_no_symbol
                  visibility : default
            path    : \\\\?\\E:\\MyWork\\Jira-tasks\\TOOLCHAIN-6239
            triple  : x86_64-pc-linux-gnu-repo
...
```