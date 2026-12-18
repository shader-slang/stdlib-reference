---
layout: stdlib-reference
---

# struct Array\<T, int N\>

*Conforms to:* [IRWArray](../../interfaces/irwarray-0123/index.html)\<[T](../../interfaces/irwarray-0123/index.html#typeparam-T)\>, [IEnumerable](../../interfaces/ienumerable-01/index.html)\<[T](../../interfaces/ienumerable-01/index.html#typeparam-T)\>

*Conditionally conforms to:* [IDifferentiable](../../interfaces/idifferentiable-01/index.html), [IDifferentiablePtrType](../../interfaces/idifferentiableptrtype-01fi/index.html)

## Generic Parameters

####  <a id="typeparam-T"></a>T
####  <a id="decl-N"></a>N  : int

## Methods

* [getCount](getcount-3)
* [makeCursor](makecursor-4)
* [readAndMoveNext](readandmovenext-47b)
* [dzero](dzero)
* [dadd](dadd)

## Conditional Conformances

### Conformance to IDifferentiable
`Array<T, int N>` additionally conforms to `IDifferentiable` when the following conditions are met:

  * [T](index.html#typeparam-T) : [IDifferentiable](../../interfaces/idifferentiable-01/index.html)
### Conformance to IDifferentiablePtrType
`Array<T, int N>` additionally conforms to `IDifferentiablePtrType` when the following conditions are met:

  * [T](index.html#typeparam-T) : [IDifferentiablePtrType](../../interfaces/idifferentiableptrtype-01fi/index.html)

<!-- RTD-TOC-START
```{toctree}
:titlesonly:
:hidden:

Cursor <cursor-0>
Differential <differential-0>
dadd <dadd>
dzero <dzero>
getCount <getcount-3>
makeCursor <makecursor-4>
readAndMoveNext <readandmovenext-47b>
```
RTD-TOC-END -->
