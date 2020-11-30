## Program Repository-Specific

The terms below have specific meaning when used in the context of the program repository.

<dl>

<dt><a name="compilation">Compilation</a></dt>
<dd>
The results of the compiler translating an individual <a href="#translation-unit">translation unit</a>. A structure containing: the compilation <a href="#triple">triple</a>; path of the original <a href="#ticket-file">ticket file</a> (where available; used during garbage collection); and zero-or-more <a href="#definition">definitions<a>.
</dd>

<dt><a name="definition">Definition</a></dt>
<dd>
A definition of an individual named function or global data object. A structure containing: the name of the entity; an associated <a href="#fragment">fragment</a>; a <a href="#linkage">linkage type</a>. Associates a name with the <a href="#fragment-entry-point">fragment entry-point</a> of the attached <a href="#fragment">fragment</a>.
</dd>

<dt><a name="external-fixup">External fixup</a></dt>
<dd>
<p>A reference relative to the <a href="#fragment-entry-point">fragment entry-point</a> of a named program entity and an ABI-specific type-code describing of the action to be performed when <a href="#relocation">relocating</a> the owning section.</p>

<p>The name is provided as a member of the external-fixup structure. This is mapped to a corresponding <a href="#definition">definition</a> at link-time once the global symbol table has been built.<p>
</dd>

<dt><a name="fragment">Fragment</a></dt>
<dd>
A collection of <a href="#section">sections</a>. A fragment represents the code and/or data of an individual program element such as a function of data object. Each <a href="#section">section</a> has a type code which determines the meaning of the associated data.
</dd>

<dt><a name="fragment-entry-point">Fragment entry point</a></dt>
<dd>
The first byte of the <a href="#section">section</a> with the lowest-numbered type code in a <a href="#fragment">fragment</a>.
</dd>

<dt><a name="internal-fixup">Internal fixup</a></dt>
<dd>
A reference to a specific offset of a <a href="#section">section</a> within the owning <a href="#fragment">fragment</a> and an ABI-specific type-code describing of the action to be performed when <a href="#relocation">relocating</a> the owning section.
</dd>

<dt><a name="linkage">Linkage</a></dt>
<dd>
An enumeration which describes how a named entity should interact with other named entities in a collection of <a href="#compilation">compilations</a>. The available linkage types are based on those <a href="http://llvm.org/docs/LangRef.html#linkage-types">available in LLVM IR</a>. The rules for symbol resolution in a static linker are set out in <a href="../%5Brld%5D-Symbol-resolution-rules#the-global-symbol-table">this table</a>.
</dd>

<dt><a name="linked-definition">Linked definition</a></dt>
<dd>
The compiler can create new functions and variables as a result of applying certain optimizations. These entities don’t appear in the source code but must nonetheless appear in the resulting <a href="#compilation">compilation</a>. Where a <a href="#fragment">fragment</a> references one or more of these related <a href="#definition">definitions</a>, it contains a section holding an array whose elements each point to a specific <a href="#definition">definition</a> instance.
</dd>

<dt><a name="section">Section</a></dt>
<dd>A structure containing a <a href="#blob">BLOB</a> and collections of zero-or-more <a href="#internal-fixup">internal-</a> and/or <a href="#external-fixup">external-fixups</a>.</dd>

<dt><a name="ticket">Ticket</a></dt>
<dd>
A unique value which serves as the key to locate a specific <a href="#compilation">compilation</a>.
</dd>

<dt><a name="ticket-file">Ticket file</a></dt>
<dd>
A file containing a <a href="#ticket">ticket</a>. Created by the compiler after it has completed translating an individual <a href="#translation-unit">translation unit</a>.
</dd>

</dl>

## Other definitions

The terminology in this section is not specific to the Program Repository, but is included here for reference.

<dl>

<dt><a name="blob">BLOB</a></dt>
<dd>A Binary Large OBject is a collection of binary data stored as a single entity in a database management system. (<a href="https://en.wikipedia.org/wiki/Binary_large_object">wikipedia</a>)</dd>


<dt><a name="translation-unit">Translation unit</a></dt>
<dd>The ultimate input to a C or C++ compiler from which an object file is generated. (<a href="https://en.wikipedia.org/wiki/Translation_unit_(programming)">wikipedia</a>)</dd>


<dt><a name="triple">Triple</a></dt>
<dd>A description of the platform on which code runs. It contains three fields or more fields indicating the name of the CPU family/model, the vendor, and the operating system name. (<a href="https://wiki.osdev.org/Target_Triplet">wiki.osdev.org</a>)</dd>


<dt><a name="relocation">Relocation</a></dt>
<dd>The process of assigning load addresses for position-dependent code and data of a program and adjusting the code and data to reflect the assigned addresses. (<a href="https://en.wikipedia.org/wiki/Relocation_(computing)">wikipedia</a>)</dd>

</dl>
