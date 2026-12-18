---
layout: stdlib-reference
---

# IEnumerable\<T\>\.readAndMoveNext

## Description

Return the element at <span class='code'><a href="readandmovenext-47b.html#decl-cursor" class="code_param">cursor</a></span> and move <span class='code'><a href="readandmovenext-47b.html#decl-cursor" class="code_param">cursor</a></span> to the element after it, or return
<span class='code'>none</span> when <span class='code'><a href="readandmovenext-47b.html#decl-cursor" class="code_param">cursor</a></span> is past the last element.

Precondition: <span class='code'><a href="readandmovenext-47b.html#decl-cursor" class="code_param">cursor</a></span> is valid for this sequence.




## Signature 

<pre>
<a href="../../types/optional-0/index.html" class="code_type">Optional</a>&lt;<a href="index.html#typeparam-T" class="code_type">T</a>&gt; <a href="index.html" class="code_type">IEnumerable</a>&lt;<a href="index.html#typeparam-T" class="code_type">T</a>&gt;.<a href="readandmovenext-47b.html">readAndMoveNext</a>(<span class="code_keyword">inout</span> Cursor <a href="readandmovenext-47b.html#decl-cursor" class="code_param">cursor</a>);

</pre>

## Parameters

####  <a id="decl-cursor"></a>cursor  : Cursor

