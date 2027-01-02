---
layout: stdlib-reference
---

# printf

## Description

Print a message to the debug output.



## Signature 

<pre>
<span class="code_keyword">void</span> <a href="printf.html">printf</a>&lt;<span class="code_keyword">each</span> <a href="printf.html#typeparam-T" class="code_type">T</a>&gt;(
    <a href="../types/nativestring-06/index.html" class="code_type">NativeString</a> <a href="printf.html#decl-format" class="code_param">format</a>,
    <a href="printf.html#typeparam-T" class="code_type">T</a> <a href="printf.html#decl-args" class="code_param">args</a>);

</pre>

## Generic Parameters

####  <a id="typeparam-T"></a>T
The variadic type pack parameter for the arguments to be printed.


## Parameters

####  <a id="decl-format"></a>format  : [NativeString](../types/nativestring-06/index.html)
The format string.

####  <a id="decl-args"></a>args  : [T](printf.html#typeparam-T)
(optional) The arguments to be printed.


## Remarks
The function maps to <span class='code'><a href="printf.html">printf</a></span> for HLSL, CPU and CUDA targets, maps to <span class='code'>OpDebugPrintf</span> for SPIR-V target,
maps to <span class='code'>debugPrintfEXT</span> for GLSL target, and maps to <span class='code'>os_log_default.<a href="log.html">log</a></span> for Metal target.
Depending on the target and execution environment, the function may have no effect.

## Example

```cpp
void test(int x, float y)
{
    printf("hello world!\n");
    printf(R"(x = "%d", y = "%f")", x, y);
}
```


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

Requires capability: `metallib_3_2`.
#### spirv
Available in all stages.

Requires capability: `SPV_KHR_non_semantic_info`.
#### cpu_kernel_llvm
Available in all stages.

#### cpu_host_llvm
Available in all stages.

#### slangvm
Available in all stages.



