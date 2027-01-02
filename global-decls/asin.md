---
layout: stdlib-reference
---

# asin

## Description

Arc sine. Returns the angle whose sine is the specified number.



## Signature 

<pre>
<a href="asin.html#typeparam-T" class="code_type">T</a> <a href="asin.html">asin</a>&lt;<a href="asin.html#typeparam-T" class="code_type">T</a>&gt;(<a href="asin.html#typeparam-T" class="code_type">T</a> <a href="asin.html#decl-x" class="code_param">x</a>)
    <span class='code_keyword'>where</span> <a href="asin.html#typeparam-T" class="code_type">T</a> : <a href="../interfaces/0_builtinfloatingpointtype-029hm/index.html" class="code_type">__BuiltinFloatingPointType</a>;

<a href="../types/vector/index.html" class="code_type">vector</a>&lt;<a href="asin.html#typeparam-T" class="code_type">T</a>, <a href="asin.html#decl-N" class="code_var">N</a>&gt; <a href="asin.html">asin</a>&lt;<a href="asin.html#typeparam-T" class="code_type">T</a>, <span class="code_keyword">int</span> <a href="asin.html#decl-N" class="code_var">N</a>&gt;(<a href="../types/vector/index.html" class="code_type">vector</a>&lt;<a href="asin.html#typeparam-T" class="code_type">T</a>, <a href="asin.html#decl-N" class="code_var">N</a>&gt; <a href="asin.html#decl-x" class="code_param">x</a>)
    <span class='code_keyword'>where</span> <a href="asin.html#typeparam-T" class="code_type">T</a> : <a href="../interfaces/0_builtinfloatingpointtype-029hm/index.html" class="code_type">__BuiltinFloatingPointType</a>;

<a href="../types/matrix/index.html" class="code_type">matrix</a>&lt;<a href="asin.html#typeparam-T" class="code_type">T</a>, <a href="asin.html#decl-N" class="code_var">N</a>, <a href="asin.html#decl-M" class="code_var">M</a>&gt; <a href="asin.html">asin</a>&lt;<a href="asin.html#typeparam-T" class="code_type">T</a>, <span class="code_keyword">int</span> <a href="asin.html#decl-N" class="code_var">N</a>, <span class="code_keyword">int</span> <a href="asin.html#decl-M" class="code_var">M</a>&gt;(<a href="../types/matrix/index.html" class="code_type">matrix</a>&lt;<a href="asin.html#typeparam-T" class="code_type">T</a>, <a href="asin.html#decl-N" class="code_var">N</a>, <a href="asin.html#decl-M" class="code_var">M</a>&gt; <a href="asin.html#decl-x" class="code_param">x</a>)
    <span class='code_keyword'>where</span> <a href="asin.html#typeparam-T" class="code_type">T</a> : <a href="../interfaces/0_builtinfloatingpointtype-029hm/index.html" class="code_type">__BuiltinFloatingPointType</a>;

</pre>

## Generic Parameters

####  <a id="typeparam-T"></a>T: [\_\_BuiltinFloatingPointType](../interfaces/0_builtinfloatingpointtype-029hm/index.html)
####  <a id="decl-N"></a>N  : int
####  <a id="decl-M"></a>M  : int

## Parameters

####  <a id="decl-x"></a>x  : [T](asin.html#typeparam-T)
The sine value.

####  <a id="decl-x"></a>x  : [vector](../types/vector/index.html)\<[T](../types/vector/index.html#typeparam-T), [N](../types/vector/index.html#decl-N)\>
The sine value.

####  <a id="decl-x"></a>x  : [matrix](../types/matrix/index.html)\<[T](../types/matrix/t-0.html), [N](../types/matrix/index.html#decl-N), [M](../types/matrix/index.html#decl-M)\>
The sine value.


## Return value
The angle in radians, in the range of [-pi/2, pi/2].


## Availability and Requirements

Defined for the following targets:

#### hlsl
Available in all stages.

#### glsl
Available in all stages.

#### cpu_kernel_cpp
Available in all stages.

#### cpu_host_cpp
Available in all stages.

#### cuda
Available in all stages.

#### metal
Available in all stages.

#### wgsl
Available in all stages.

#### spirv
Available in all stages.

#### cpu_kernel_llvm
Available in all stages.

#### cpu_host_llvm
Available in all stages.



