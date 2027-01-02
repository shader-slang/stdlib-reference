---
layout: stdlib-reference
---

# fmod

## Description

Floating point remainder of x/y.
The floating-point remainder is calculated such that x = i * y + f,
where i is an integer, f has the same sign as x, and the absolute value
of f is less than the absolute value of y.



## Signature 

<pre>
<a href="fmod.html#typeparam-T" class="code_type">T</a> <a href="fmod.html">fmod</a>&lt;<a href="fmod.html#typeparam-T" class="code_type">T</a>&gt;(
    <a href="fmod.html#typeparam-T" class="code_type">T</a> <a href="fmod.html#decl-x" class="code_param">x</a>,
    <a href="fmod.html#typeparam-T" class="code_type">T</a> <a href="fmod.html#decl-y" class="code_param">y</a>)
    <span class='code_keyword'>where</span> <a href="fmod.html#typeparam-T" class="code_type">T</a> : <a href="../interfaces/0_builtinfloatingpointtype-029hm/index.html" class="code_type">__BuiltinFloatingPointType</a>;

<a href="../types/vector/index.html" class="code_type">vector</a>&lt;<a href="fmod.html#typeparam-T" class="code_type">T</a>, <a href="fmod.html#decl-N" class="code_var">N</a>&gt; <a href="fmod.html">fmod</a>&lt;<a href="fmod.html#typeparam-T" class="code_type">T</a>, <span class="code_keyword">int</span> <a href="fmod.html#decl-N" class="code_var">N</a>&gt;(
    <a href="../types/vector/index.html" class="code_type">vector</a>&lt;<a href="fmod.html#typeparam-T" class="code_type">T</a>, <a href="fmod.html#decl-N" class="code_var">N</a>&gt; <a href="fmod.html#decl-x" class="code_param">x</a>,
    <a href="../types/vector/index.html" class="code_type">vector</a>&lt;<a href="fmod.html#typeparam-T" class="code_type">T</a>, <a href="fmod.html#decl-N" class="code_var">N</a>&gt; <a href="fmod.html#decl-y" class="code_param">y</a>)
    <span class='code_keyword'>where</span> <a href="fmod.html#typeparam-T" class="code_type">T</a> : <a href="../interfaces/0_builtinfloatingpointtype-029hm/index.html" class="code_type">__BuiltinFloatingPointType</a>;

<a href="../types/matrix/index.html" class="code_type">matrix</a>&lt;<a href="fmod.html#typeparam-T" class="code_type">T</a>, <a href="fmod.html#decl-N" class="code_var">N</a>, <a href="fmod.html#decl-M" class="code_var">M</a>&gt; <a href="fmod.html">fmod</a>&lt;<a href="fmod.html#typeparam-T" class="code_type">T</a>, <span class="code_keyword">int</span> <a href="fmod.html#decl-N" class="code_var">N</a>, <span class="code_keyword">int</span> <a href="fmod.html#decl-M" class="code_var">M</a>&gt;(
    <a href="../types/matrix/index.html" class="code_type">matrix</a>&lt;<a href="fmod.html#typeparam-T" class="code_type">T</a>, <a href="fmod.html#decl-N" class="code_var">N</a>, <a href="fmod.html#decl-M" class="code_var">M</a>&gt; <a href="fmod.html#decl-x" class="code_param">x</a>,
    <a href="../types/matrix/index.html" class="code_type">matrix</a>&lt;<a href="fmod.html#typeparam-T" class="code_type">T</a>, <a href="fmod.html#decl-N" class="code_var">N</a>, <a href="fmod.html#decl-M" class="code_var">M</a>&gt; <a href="fmod.html#decl-y" class="code_param">y</a>)
    <span class='code_keyword'>where</span> <a href="fmod.html#typeparam-T" class="code_type">T</a> : <a href="../interfaces/0_builtinfloatingpointtype-029hm/index.html" class="code_type">__BuiltinFloatingPointType</a>;

</pre>

## Generic Parameters

####  <a id="typeparam-T"></a>T: [\_\_BuiltinFloatingPointType](../interfaces/0_builtinfloatingpointtype-029hm/index.html)
####  <a id="decl-N"></a>N  : int
####  <a id="decl-M"></a>M  : int

## Parameters

####  <a id="decl-x"></a>x  : [T](fmod.html#typeparam-T)
The dividend.

####  <a id="decl-y"></a>y  : [T](fmod.html#typeparam-T)
The divisor.

####  <a id="decl-x"></a>x  : [vector](../types/vector/index.html)\<[T](../types/vector/index.html#typeparam-T), [N](../types/vector/index.html#decl-N)\>
The dividend.

####  <a id="decl-y"></a>y  : [vector](../types/vector/index.html)\<[T](../types/vector/index.html#typeparam-T), [N](../types/vector/index.html#decl-N)\>
The divisor.

####  <a id="decl-x"></a>x  : [matrix](../types/matrix/index.html)\<[T](../types/matrix/t-0.html), [N](../types/matrix/index.html#decl-N), [M](../types/matrix/index.html#decl-M)\>
The dividend.

####  <a id="decl-y"></a>y  : [matrix](../types/matrix/index.html)\<[T](../types/matrix/t-0.html), [N](../types/matrix/index.html#decl-N), [M](../types/matrix/index.html#decl-M)\>
The divisor.


## Return value
The floating-point remainder of x/y.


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



