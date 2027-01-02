---
layout: stdlib-reference
---

# exp10

## Description

Computes base-10 exponent.



## Signature 

<pre>
/// Requires Capability Set 1:
<a href="exp10.html#typeparam-T" class="code_type">T</a> <a href="exp10.html">exp10</a>&lt;<a href="exp10.html#typeparam-T" class="code_type">T</a>&gt;(<a href="exp10.html#typeparam-T" class="code_type">T</a> <a href="exp10.html#decl-x" class="code_param">x</a>)
    <span class='code_keyword'>where</span> <a href="exp10.html#typeparam-T" class="code_type">T</a> : <a href="../interfaces/0_builtinfloatingpointtype-029hm/index.html" class="code_type">__BuiltinFloatingPointType</a>;

/// Requires Capability Set 1:
<a href="../types/vector/index.html" class="code_type">vector</a>&lt;<a href="exp10.html#typeparam-T" class="code_type">T</a>, <a href="exp10.html#decl-N" class="code_var">N</a>&gt; <a href="exp10.html">exp10</a>&lt;<a href="exp10.html#typeparam-T" class="code_type">T</a>, <span class="code_keyword">int</span> <a href="exp10.html#decl-N" class="code_var">N</a>&gt;(<a href="../types/vector/index.html" class="code_type">vector</a>&lt;<a href="exp10.html#typeparam-T" class="code_type">T</a>, <a href="exp10.html#decl-N" class="code_var">N</a>&gt; <a href="exp10.html#decl-x" class="code_param">x</a>)
    <span class='code_keyword'>where</span> <a href="exp10.html#typeparam-T" class="code_type">T</a> : <a href="../interfaces/0_builtinfloatingpointtype-029hm/index.html" class="code_type">__BuiltinFloatingPointType</a>;

/// Requires Capability Set 1:
<a href="../types/matrix/index.html" class="code_type">matrix</a>&lt;<a href="exp10.html#typeparam-T" class="code_type">T</a>, <a href="exp10.html#decl-N" class="code_var">N</a>, <a href="exp10.html#decl-M" class="code_var">M</a>&gt; <a href="exp10.html">exp10</a>&lt;<a href="exp10.html#typeparam-T" class="code_type">T</a>, <span class="code_keyword">int</span> <a href="exp10.html#decl-N" class="code_var">N</a>, <span class="code_keyword">int</span> <a href="exp10.html#decl-M" class="code_var">M</a>&gt;(<a href="../types/matrix/index.html" class="code_type">matrix</a>&lt;<a href="exp10.html#typeparam-T" class="code_type">T</a>, <a href="exp10.html#decl-N" class="code_var">N</a>, <a href="exp10.html#decl-M" class="code_var">M</a>&gt; <a href="exp10.html#decl-x" class="code_param">x</a>)
    <span class='code_keyword'>where</span> <a href="exp10.html#typeparam-T" class="code_type">T</a> : <a href="../interfaces/0_builtinfloatingpointtype-029hm/index.html" class="code_type">__BuiltinFloatingPointType</a>;

/// Requires Capability Set 2:
<a href="../types/coopvec-04/index.html" class="code_type">CoopVec</a>&lt;<a href="exp10.html#typeparam-T" class="code_type">T</a>, <a href="exp10.html#decl-N" class="code_var">N</a>&gt; <a href="exp10.html">exp10</a>&lt;<a href="exp10.html#typeparam-T" class="code_type">T</a>, <span class="code_keyword">int</span> <a href="exp10.html#decl-N" class="code_var">N</a>&gt;(<a href="../types/coopvec-04/index.html" class="code_type">CoopVec</a>&lt;<a href="exp10.html#typeparam-T" class="code_type">T</a>, <a href="exp10.html#decl-N" class="code_var">N</a>&gt; <a href="exp10.html#decl-x" class="code_param">x</a>)
    <span class='code_keyword'>where</span> <a href="exp10.html#typeparam-T" class="code_type">T</a> : <a href="../interfaces/0_builtinfloatingpointtype-029hm/index.html" class="code_type">__BuiltinFloatingPointType</a>;

</pre>

## Generic Parameters

####  <a id="typeparam-T"></a>T: [\_\_BuiltinFloatingPointType](../interfaces/0_builtinfloatingpointtype-029hm/index.html)
####  <a id="decl-N"></a>N  : int
####  <a id="decl-M"></a>M  : int

## Parameters

####  <a id="decl-x"></a>x  : [T](exp10.html#typeparam-T)
The input value.

####  <a id="decl-x"></a>x  : [vector](../types/vector/index.html)\<[T](../types/vector/index.html#typeparam-T), [N](../types/vector/index.html#decl-N)\>
The input value.

####  <a id="decl-x"></a>x  : [matrix](../types/matrix/index.html)\<[T](../types/matrix/t-0.html), [N](../types/matrix/index.html#decl-N), [M](../types/matrix/index.html#decl-M)\>
The input value.

####  <a id="decl-x"></a>x  : [CoopVec](../types/coopvec-04/index.html)\<[T](../types/coopvec-04/index.html#typeparam-T), [N](../types/coopvec-04/index.html#decl-N)\>
The input value.


## Return value
The base-10 exponent of <span class='code'><a href="exp10.html#decl-x" class="code_param">x</a></span>.


## Availability and Requirements

### Capability Set 1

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


### Capability Set 2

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

#### spirv
Available in all stages.

Requires capability: `spvCooperativeVectorNV`.


