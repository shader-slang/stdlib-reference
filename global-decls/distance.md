---
layout: stdlib-reference
---

# distance

## Description

Vector distance. Returns the distance between two points.



## Signature 

<pre>
<a href="distance.html#typeparam-T" class="code_type">T</a> <a href="distance.html">distance</a>&lt;<a href="distance.html#typeparam-T" class="code_type">T</a>, <span class="code_keyword">int</span> <a href="distance.html#decl-N" class="code_var">N</a>&gt;(
    <a href="../types/vector/index.html" class="code_type">vector</a>&lt;<a href="distance.html#typeparam-T" class="code_type">T</a>, <a href="distance.html#decl-N" class="code_var">N</a>&gt; <a href="distance.html#decl-x" class="code_param">x</a>,
    <a href="../types/vector/index.html" class="code_type">vector</a>&lt;<a href="distance.html#typeparam-T" class="code_type">T</a>, <a href="distance.html#decl-N" class="code_var">N</a>&gt; <a href="distance.html#decl-y" class="code_param">y</a>)
    <span class='code_keyword'>where</span> <a href="distance.html#typeparam-T" class="code_type">T</a> : <a href="../interfaces/0_builtinfloatingpointtype-029hm/index.html" class="code_type">__BuiltinFloatingPointType</a>;

<a href="distance.html#typeparam-T" class="code_type">T</a> <a href="distance.html">distance</a>&lt;<a href="distance.html#typeparam-T" class="code_type">T</a>&gt;(
    <a href="distance.html#typeparam-T" class="code_type">T</a> <a href="distance.html#decl-x" class="code_param">x</a>,
    <a href="distance.html#typeparam-T" class="code_type">T</a> <a href="distance.html#decl-y" class="code_param">y</a>)
    <span class='code_keyword'>where</span> <a href="distance.html#typeparam-T" class="code_type">T</a> : <a href="../interfaces/0_builtinfloatingpointtype-029hm/index.html" class="code_type">__BuiltinFloatingPointType</a>;

</pre>

## Generic Parameters

####  <a id="typeparam-T"></a>T: [\_\_BuiltinFloatingPointType](../interfaces/0_builtinfloatingpointtype-029hm/index.html)
####  <a id="decl-N"></a>N  : int

## Parameters

####  <a id="decl-x"></a>x  : [vector](../types/vector/index.html)\<[T](../types/vector/index.html#typeparam-T), [N](../types/vector/index.html#decl-N)\>
The first point.

####  <a id="decl-y"></a>y  : [vector](../types/vector/index.html)\<[T](../types/vector/index.html#typeparam-T), [N](../types/vector/index.html#decl-N)\>
The second point.

####  <a id="decl-x"></a>x  : [T](distance.html#typeparam-T)
The first point.

####  <a id="decl-y"></a>y  : [T](distance.html#typeparam-T)
The second point.


## Return value
The distance between <span class='code'><a href="distance.html#decl-x" class="code_param">x</a></span> and <span class='code'><a href="distance.html#decl-y" class="code_param">y</a></span>.

## Remarks
This function is equivalent to <span class='code'><a href="length.html">length</a>(<a href="length.html#decl-x" class="code_param">x</a>-y)</span>. When <span class='code'><a href="distance.html#decl-x" class="code_param">x</a></span> and <span class='code'><a href="distance.html#decl-y" class="code_param">y</a></span> are scalars, this function is equivalent to <span class='code'><a href="abs.html">abs</a>(<a href="abs.html#decl-x" class="code_param">x</a>-y)</span>.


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



