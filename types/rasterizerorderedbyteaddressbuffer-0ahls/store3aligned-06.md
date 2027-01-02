---
layout: stdlib-reference
---

# RasterizerOrderedByteAddressBuffer\.Store3Aligned

## Description

Set three values to the buffer at the specified location, the address will be aligned
to the alignment of <span class='code'>uint3</span>, which is 12.



## Signature 

<pre>
<span class="code_keyword">void</span> <a href="index.html" class="code_type">RasterizerOrderedByteAddressBuffer</a>.<a href="store3aligned-06.html">Store3Aligned</a>(
    <span class="code_keyword">uint</span> <a href="store3aligned-06.html#decl-address" class="code_param">address</a>,
    <a href="../vector/index.html" class="code_type">vector</a>&lt;<span class="code_keyword">uint</span>, 3&gt; <a href="store3aligned-06.html#decl-value" class="code_param">value</a>);

</pre>

## Parameters

####  <a id="decl-address"></a>address  : uint
The input address in bytes, which must be a multiple of 4 (the natural alignment of <span class='code'>uint3</span>).

####  <a id="decl-value"></a>value  : [vector](../vector/index.html)\<uint, 3\>
Three input values.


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



