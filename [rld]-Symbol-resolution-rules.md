### Table of Contents

* [Internal symbols](#internal-symbols)
* [The global symbol table](#the-global-symbol-table)
  * [Key](#key)
  * [Tests](#tests)

## Internal Symbols

A definition of an `internal`/`internal_no_symbol` will _always_ supplant an identically named entry in the global symbol table. That is, a reference will always prefer to bind to an `internal` or `internal_no_symbol` name over a name in the global symbol table.

## The Global Symbol Table

This table shows the rules for symbol definition and overriding. That is, it shows what happens when the linker encounters a name either for the first time, or where there is an existing symbol table entry. The table columns show the “before” state of the symbol (every symbol starts as `undef`); the rows show each symbol type for a colliding name, and each cell then defines how the linker reacts to a redefinition.

The current implementation treats `link_once_any` and `link_once_odr` as synonyms; likewise `weak_any` and `weak_odr`. Each gets a single entry (as **link-once** and **weak** respectively) in the table below.

<table>
  <thead>
    <tr>
      <th colspan="2" rowspan="2"></th>
      <th colspan="6">Existing Definition</th>
    </tr>
    <tr>
      <th>undef</th>
      <th>append</th>
      <th>common</th>
      <th>external</th>
      <th>link-once</th>
      <th>weak</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th rowspan="5">New Definition</th>
      <th>append</th>
      <td>✓</td>
      <td>Appends</td>
      <td>✗</td>
      <td>✗</td>
      <td>✗</td>
      <td>✗</td>
    </tr>
    <tr>
      <th>common</th>
      <td>✓</td>
      <td>✗</td>
      <td>Largest</td>
      <td>Ignored</td>
      <td>✗</td>
      <td>Replaces</td>
    </tr>
    <tr>
      <th>external</th>
      <td>✓</td>
      <td>✗</td>
      <td>Replaces</td>
      <td>✗</td>
      <td>✗</td>
      <td>Replaces</td>
    </tr>
    <tr>
      <th>link-once</th>
      <td>✓</td>
      <td>✗</td>
      <td>✗</td>
      <td>✗</td>
      <td>Lowest<br>Ordinal</td>
      <td>✗</td>
    </tr>
    <tr>
      <th>weak</th>
      <td>✓</td>
      <td>✗</td>
      <td>Ignored</td>
      <td>Ignored</td>
      <td>✗</td>
      <td>Lowest<br>Ordinal</td>
    </tr>
  </tbody>
</table>

### Key

- “undef” can be thought of as the initial state of every symbol, whether it has been entered into the symbol table yet or not. An “undef” entry is created in the symbol table for a symbol that is referenced but not yet defined.
- ✓ — The new symbol is unconditionally accepted.
- ✗ — The linker emits an error: probably “duplicate symbol”.
- “Appends” — The new definition is added to the existing (order is given by the compilation’s ordinal value).
- “Replaces” — The original symbol definition is discarded and replaced with the new.
- “Ignored” — The new symbol definition is discarded; the original definition is not affected.
- “Lowest Ordinal” — The linker chooses the definition from the compilation with the lowest ordinal value. If the new definition has a lower ordinal that the existing, the new replaces the existing; if the new ordinal is greater, the existing definition is retained. This ensures that the linker’s output is identical even whilst its use of threads makes the order of processing definitions unpredictable.
- “Largest” — If the new symbol is larger than the existing, the new symbol Replaces the existing; if the sizes are equal, select the Lowest Ordinal; otherwise it is Ignored.

### Tests

The table below shows the unit tests which verify the correct symbol symbol resolution for all of the possible combinations. Cells containing one or more linkage types in angle-brackets denote parameterized unit tests.
 
|                | undef | append | common | external | link-once | weak | 
| :------------: | :---: | :----: | :----: | :------: | :-------: | :---: |
| **append**     | RefBeforeDef \<append\>    | TEST\_F(Append,LowerOrdinalFirst)<br>TEST\_F(Append,LowerOrdinalSecond) |
 | Collision \<common,append\> | Collision \<external,append\> | Collision \<link\_once\_any,append\> \<link\_once\_odr,append\>    | Collision \<weak\_any,append\> \<weak\_odr,append\> |
| **common**     | RefBeforeDef \<common\>    | Collision \<append,common\> | TEST\_F(Largest,ALtB) TEST\_F(Largest,AGtB) TEST\_F(Largest,AEqBLowestOrdinalFirst) TEST\_F(Largest,AEqBHighestOrdinalFirst) | Ignored \<external,common\> | Collision \<link\_once\_any,common\> \<link\_once\_odr,common\>  | Replaces \<weak\_any,common\> \<weak\_odr,common\> |
| **external**   | RefBeforeDef \<external\> | Collision \<append,external\> | Replaces \<common,external\> | Collision \<external,external\> | Collision \<link\_once\_any,external\> \<link\_once\_odr,external\> | Replaces \<weak\_any,extern\> \<weak\_odr,extern\> |
| **link-once** | RefBeforeDef \<link\_once\_any\> \<link\_once\_odr\> | Collision \<append,link\_once\_any\> \<collision,link\_once\_odr\> | Collision \<common,link\_once\_any\> \<common,link\_once\_odr\> | Collision \<external,link\_once\_any\> \<external,link\_once\_odr\> | LowestOrdinal \<link\_once\_any,link\_once\_any\> \<link\_once\_any,link\_once\_odr\> \<link\_once\_odr,link\_once\_odr\> \<link\_once\_odr,link\_once\_any\> | Collision \<weak\_any,link\_once\_any\> \<weak\_any,link\_once\_odr\> \<weak\_odr,link\_once\_any\> \<weak\_odr,link\_once\_odr\> |
| **weak**      | RefBeforeDef \<weak\_odr\> \<weak\_any\> | Collision \<append,weak\_any\> \<append,weak\_odr\> | Ignored \<common,weak\_any\> \<common,weak\_odr\> | Ignored \<external,weak\_any\> \<external,weak\_odr\> | Collision \<link\_once\_any,weak\_any\> \<link\_once\_odr,weak\_any\> \<link\_once\_odr,weak\_any\> \<link\_once\_odr,weak\_odr\> | LowestOrdinal \<weak\_any,weak\_any\> \<weak\_any,weak\_odr\> \<weak\_odr,weak\_odr\> \<weak\_odr,weak\_any\> |
