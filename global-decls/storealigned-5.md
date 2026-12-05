---
layout: stdlib-reference
---

# storeAligned

## Description

Store a value to a pointer with a known alignment.
Aligned stores are more efficient than unaligned stores on some platforms.



## Signature 

<pre>
<span class="code_keyword">void</span> <a href="storealigned-5.html">storeAligned</a>&lt;<span class="code_keyword">int</span> <a href="storealigned-5.html#decl-alignment" class="code_var">alignment</a>, <a href="storealigned-5.html#typeparam-T" class="code_type">T</a>, AddressSpace <a href="storealigned-5.html#decl-addrSpace" class="code_var">addrSpace</a>, <a href="storealigned-5.html#typeparam-L" class="code_type">L</a>&gt;(
    <a href="../types/ptr-0/index.html" class="code_type">Ptr</a>&lt;<a href="storealigned-5.html#typeparam-T" class="code_type">T</a>, Access.ReadWrite, AddressSpace.Generic, <a href="../types/defaultdatalayout-07b/index.html" class="code_type">DefaultDataLayout</a>&gt; <a href="storealigned-5.html#decl-ptr" class="code_param">ptr</a>,
    <a href="storealigned-5.html#typeparam-T" class="code_type">T</a> <a href="storealigned-5.html#decl-value" class="code_param">value</a>)
    <span class='code_keyword'>where</span> <a href="storealigned-5.html#typeparam-L" class="code_type">L</a> : <a href="../interfaces/ibufferdatalayout-017b/index.html" class="code_type">IBufferDataLayout</a>;

</pre>

## Generic Parameters

####  <a id="decl-alignment"></a>alignment  : int
The alignment of the store operation.

####  <a id="typeparam-T"></a>T
####  <a id="decl-addrSpace"></a>addrSpace  : AddressSpace
####  <a id="typeparam-L"></a>L: [IBufferDataLayout](../interfaces/ibufferdatalayout-017b/index.html)

## Parameters

####  <a id="decl-ptr"></a>ptr  : [Ptr](../types/ptr-0/index.html)\<[T](../types/ptr-0/index.html#typeparam-T), Access\.ReadWrite, AddressSpace\.Generic, [DefaultDataLayout](../types/defaultdatalayout-07b/index.html)\>
The pointer to store value to.

####  <a id="decl-value"></a>value  : [T](storealigned-5.html#typeparam-T)
The value to store.


## Remarks
When targeting SPIRV, this function maps to an <span class='code'>OpStore</span> instruction with the <span class='code'>Aligned</span> memory operand.
When targeting CUDA, device-pointer stores use aligned wrapper types.
The function maps to normal store operation on other targets.


