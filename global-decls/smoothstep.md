---
layout: stdlib-reference
---

# smoothstep

## Description

Smooth step (Hermite interpolation).



## Signature 

<pre>
<a href="smoothstep.html#typeparam-T" class="code_type">T</a> <a href="smoothstep.html">smoothstep</a>&lt;<a href="smoothstep.html#typeparam-T" class="code_type">T</a>&gt;(
    <a href="smoothstep.html#typeparam-T" class="code_type">T</a> <a href="smoothstep.html#decl-min" class="code_param">min</a>,
    <a href="smoothstep.html#typeparam-T" class="code_type">T</a> <a href="smoothstep.html#decl-max" class="code_param">max</a>,
    <a href="smoothstep.html#typeparam-T" class="code_type">T</a> <a href="smoothstep.html#decl-x" class="code_param">x</a>)
    <span class='code_keyword'>where</span> <a href="smoothstep.html#typeparam-T" class="code_type">T</a> : <a href="../interfaces/0_builtinfloatingpointtype-029hm/index.html" class="code_type">__BuiltinFloatingPointType</a>;

<a href="../types/vector/index.html" class="code_type">vector</a>&lt;<a href="smoothstep.html#typeparam-T" class="code_type">T</a>, <a href="smoothstep.html#decl-N" class="code_var">N</a>&gt; <a href="smoothstep.html">smoothstep</a>&lt;<a href="smoothstep.html#typeparam-T" class="code_type">T</a>, <span class="code_keyword">int</span> <a href="smoothstep.html#decl-N" class="code_var">N</a>&gt;(
    <a href="../types/vector/index.html" class="code_type">vector</a>&lt;<a href="smoothstep.html#typeparam-T" class="code_type">T</a>, <a href="smoothstep.html#decl-N" class="code_var">N</a>&gt; <a href="smoothstep.html#decl-min" class="code_param">min</a>,
    <a href="../types/vector/index.html" class="code_type">vector</a>&lt;<a href="smoothstep.html#typeparam-T" class="code_type">T</a>, <a href="smoothstep.html#decl-N" class="code_var">N</a>&gt; <a href="smoothstep.html#decl-max" class="code_param">max</a>,
    <a href="../types/vector/index.html" class="code_type">vector</a>&lt;<a href="smoothstep.html#typeparam-T" class="code_type">T</a>, <a href="smoothstep.html#decl-N" class="code_var">N</a>&gt; <a href="smoothstep.html#decl-x" class="code_param">x</a>)
    <span class='code_keyword'>where</span> <a href="smoothstep.html#typeparam-T" class="code_type">T</a> : <a href="../interfaces/0_builtinfloatingpointtype-029hm/index.html" class="code_type">__BuiltinFloatingPointType</a>;

<a href="../types/matrix/index.html" class="code_type">matrix</a>&lt;<a href="smoothstep.html#typeparam-T" class="code_type">T</a>, <a href="smoothstep.html#decl-N" class="code_var">N</a>, <a href="smoothstep.html#decl-M" class="code_var">M</a>&gt; <a href="smoothstep.html">smoothstep</a>&lt;<a href="smoothstep.html#typeparam-T" class="code_type">T</a>, <span class="code_keyword">int</span> <a href="smoothstep.html#decl-N" class="code_var">N</a>, <span class="code_keyword">int</span> <a href="smoothstep.html#decl-M" class="code_var">M</a>&gt;(
    <a href="../types/matrix/index.html" class="code_type">matrix</a>&lt;<a href="smoothstep.html#typeparam-T" class="code_type">T</a>, <a href="smoothstep.html#decl-N" class="code_var">N</a>, <a href="smoothstep.html#decl-M" class="code_var">M</a>&gt; <a href="smoothstep.html#decl-min" class="code_param">min</a>,
    <a href="../types/matrix/index.html" class="code_type">matrix</a>&lt;<a href="smoothstep.html#typeparam-T" class="code_type">T</a>, <a href="smoothstep.html#decl-N" class="code_var">N</a>, <a href="smoothstep.html#decl-M" class="code_var">M</a>&gt; <a href="smoothstep.html#decl-max" class="code_param">max</a>,
    <a href="../types/matrix/index.html" class="code_type">matrix</a>&lt;<a href="smoothstep.html#typeparam-T" class="code_type">T</a>, <a href="smoothstep.html#decl-N" class="code_var">N</a>, <a href="smoothstep.html#decl-M" class="code_var">M</a>&gt; <a href="smoothstep.html#decl-x" class="code_param">x</a>)
    <span class='code_keyword'>where</span> <a href="smoothstep.html#typeparam-T" class="code_type">T</a> : <a href="../interfaces/0_builtinfloatingpointtype-029hm/index.html" class="code_type">__BuiltinFloatingPointType</a>;

</pre>

## Generic Parameters

####  <a id="typeparam-T"></a>T: [\_\_BuiltinFloatingPointType](../interfaces/0_builtinfloatingpointtype-029hm/index.html)
####  <a id="decl-N"></a>N  : int
####  <a id="decl-M"></a>M  : int

## Parameters

####  <a id="decl-min"></a>min  : [T](smoothstep.html#typeparam-T)
The lower edge of the interpolation range.

####  <a id="decl-max"></a>max  : [T](smoothstep.html#typeparam-T)
The upper edge of the interpolation range.

####  <a id="decl-x"></a>x  : [T](smoothstep.html#typeparam-T)
The value to interpolate.

####  <a id="decl-min"></a>min  : [vector](../types/vector/index.html)\<[T](../types/vector/index.html#typeparam-T), [N](../types/vector/index.html#decl-N)\>
The lower edge of the interpolation range.

####  <a id="decl-max"></a>max  : [vector](../types/vector/index.html)\<[T](../types/vector/index.html#typeparam-T), [N](../types/vector/index.html#decl-N)\>
The upper edge of the interpolation range.

####  <a id="decl-x"></a>x  : [vector](../types/vector/index.html)\<[T](../types/vector/index.html#typeparam-T), [N](../types/vector/index.html#decl-N)\>
The value to interpolate.

####  <a id="decl-min"></a>min  : [matrix](../types/matrix/index.html)\<[T](../types/matrix/t-0.html), [N](../types/matrix/index.html#decl-N), [M](../types/matrix/index.html#decl-M)\>
The lower edge of the interpolation range.

####  <a id="decl-max"></a>max  : [matrix](../types/matrix/index.html)\<[T](../types/matrix/t-0.html), [N](../types/matrix/index.html#decl-N), [M](../types/matrix/index.html#decl-M)\>
The upper edge of the interpolation range.

####  <a id="decl-x"></a>x  : [matrix](../types/matrix/index.html)\<[T](../types/matrix/t-0.html), [N](../types/matrix/index.html#decl-N), [M](../types/matrix/index.html#decl-M)\>
The value to interpolate.


## Return value
0 if <span class='code'><a href="smoothstep.html#decl-x" class="code_param">x</a></span> is less than <span class='code'><a href="smoothstep.html#decl-min" class="code_param">min</a></span>, 1 if <span class='code'><a href="smoothstep.html#decl-x" class="code_param">x</a></span> is greater than <span class='code'><a href="smoothstep.html#decl-max" class="code_param">max</a></span>, and a smooth interpolation between 0 and 1 otherwise.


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



