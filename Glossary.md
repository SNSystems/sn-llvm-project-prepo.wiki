# Program Repository-Specific Terminology

The terminology in this section has specific meaning when used in the context of the program repository.

### Compilation

The results of the compiler translating an individual [Translation unit](#translation-unit). A structure containing: the compilation [Triple](#triple); path of the original [Ticket file](#ticket-file) (where available; used during garbage collection); and zero-or-more [Compilation-members](#compilation-member).

### Compilation member

A definition of an individual named function or global data object. A structure containing: the name of the entity; an associated [Fragment](#fragment); a [Linkage type](#linkage). Associates a name with the [Fragment entry-point](#fragment-entry-point) of the attached [Fragment](#fragment).

### External fixup

A name which references the [Fragment entry-point](#fragment-entry-point) of a named program entity and an ABI-specific type-code describing of the action to be performed when [relocating](#relocation) the owning [Section](#section).

### Fragment

A collection of [Sections](#section). A fragment represents the code and/or data of an individual program element such as a function of data object. Each [Section](#section) has a type code which determines the meaning of the associated data.

### Fragment entry point

The first byte of the [Section](#section) with the lowest-numbered type code in a [Fragment](#fragment).

### Internal fixup

A reference to a specific offset of a [Section](#section) within the owning [Fragment](#fragment) and an ABI-specific type-code describing of the action to be performed when [relocating](#relocation) the owning section.

### Linkage

An enumeration which describes how a named entity should interact with other named entities in a collection of [Compilations](#compilation). The available linkage types are based on those [available in LLVM IR](http://llvm.org/docs/LangRef.html#linkage-types). The rules for symbol resolution in a static linker are set out in [this table](https://github.com/SNSystems/rld/wiki/Symbol-resolution-rules).

### Section

A structure containing a [BLOB](#blob) and collections of zero-or-more [internal-](#internal-fixup) and/or [external-fixups](#external-fixup).


### Ticket

A unique value which serves as the key to locate a specific [Compilation](#compilation).

### Ticket file

A file containing a [Ticket](#ticket). Created by the compiler after it has completed translating an individual [Translation unit](#translation-unit).


## Other Definitions

The terminology in this section is not specific to the Program Repository, but is included here for reference.

### BLOB

A Binary Large OBject is a collection of binary data stored as a single entity in a database management system. ([wikipedia](https://en.wikipedia.org/wiki/Binary_large_object))

### Translation unit

The ultimate input to a C or C++ compiler from which an object file is generated. ([wikipedia](https://en.wikipedia.org/wiki/Translation_unit_(programming)))

### Triple

A description of the platform on which code runs. It contains three fields or more fields indicating the name of the CPU family/model, the vendor, and the operating system name. ([wiki.osdev.org](https://wiki.osdev.org/Target_Triplet))

### Relocation

The process of assigning load addresses for position-dependent code and data of a program and adjusting the code and data to reflect the assigned addresses. ([wikipedia](https://en.wikipedia.org/wiki/Relocation_(computing)))
