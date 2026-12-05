---
layout: stdlib-reference
---

# loadAligned

## Description

Load a value from a pointer with a known alignment.
Aligned loads are more efficient than unaligned loads on some platforms.



## Signature 

<pre>
<a href="loadaligned-4.html#typeparam-T" class="code_type">T</a> <a href="loadaligned-4.html">loadAligned</a>&lt;<span class="code_keyword">int</span> <a href="loadaligned-4.html#decl-alignment" class="code_var">alignment</a>, <a href="loadaligned-4.html#typeparam-T" class="code_type">T</a>, Access <a href="loadaligned-4.html#decl-access" class="code_var">access</a>, AddressSpace <a href="loadaligned-4.html#decl-addrSpace" class="code_var">addrSpace</a>, <a href="loadaligned-4.html#typeparam-L" class="code_type">L</a>&gt;(
    <a href="../types/ptr-0/index.html" class="code_type">Ptr</a>&lt;<a href="loadaligned-4.html#typeparam-T" class="code_type">T</a>, AddressSpace.Generic, <a href="../types/defaultdatalayout-07b/index.html" class="code_type">DefaultDataLayout</a>&gt; <a href="loadaligned-4.html#decl-ptr" class="code_param">ptr</a>)
    <span class='code_keyword'>where</span> <a href="loadaligned-4.html#typeparam-L" class="code_type">L</a> : <a href="../interfaces/ibufferdatalayout-017b/index.html" class="code_type">IBufferDataLayout</a>;

</pre>

## Generic Parameters

####  <a id="decl-alignment"></a>alignment  : int
The alignment of the load operation.

####  <a id="typeparam-T"></a>T
####  <a id="decl-access"></a>access  : Access
####  <a id="decl-addrSpace"></a>addrSpace  : AddressSpace
####  <a id="typeparam-L"></a>L: [IBufferDataLayout](../interfaces/ibufferdatalayout-017b/index.html)

## Parameters

####  <a id="decl-ptr"></a>ptr  : [Ptr](../types/ptr-0/index.html)\<[T](../types/ptr-0/index.html#typeparam-T), AddressSpace\.Generic, [DefaultDataLayout](../types/defaultdatalayout-07b/index.html)\>
The pointer to load from.


## Return value
The value loaded from the pointer.

## Remarks
When targeting SPIRV, this function maps to an <span class='code'>OpLoad</span> instruction with the <span class='code'>Aligned</span> memory operand.
When targeting CUDA, device-pointer loads use aligned wrapper types and immutable
device-pointer loads may use <span class='code'>__ldg</span>.
The function maps to normal load operation on other targets.


