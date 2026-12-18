---
layout: stdlib-reference
---

# interface IEnumerable\<T\>

## Description

Represents types whose elements a loop of the form <span class='code'>for(x <span class="code_keyword">in</span> sequence)</span> can visit.

## Generic Parameters

####  <a id="typeparam-T"></a>T
The type of the elements.


## Associated types

#### _Cursor

The type of a cursor of the sequence. 

## Methods

* [makeCursor](makecursor-4)
* [readAndMoveNext](readandmovenext-47b)

## Remarks

This interface is implemented by <span class='code'><a href="../../types/array-0/index.html" class="code_type">Array</a></span>.

A sequence hands out its elements through a *cursor*, a value that records how far a
traversal of the sequence has come. The sequence keeps the elements and a cursor keeps only
a position, so a traversal does not copy the sequence.

The loop <span class='code'>for(x <span class="code_keyword">in</span> sequence)body</span>, which is part of Slang 202c, requires that the type of
<span class='code'>sequence</span> conforms to this interface for one type <span class='code'><a href="index.html#typeparam-T" class="code_type">T</a></span>. The loop evaluates <span class='code'>sequence</span> once,
calls <span class='code'><a href="makecursor-4.html">makeCursor</a>()</span> once, and then calls <span class='code'><a href="readandmovenext-47b.html">readAndMoveNext</a></span> before each iteration. The loop
runs <span class='code'>body</span> with the returned element as <span class='code'>x</span>, which <span class='code'>body</span> cannot assign to, and ends when
<span class='code'><a href="readandmovenext-47b.html">readAndMoveNext</a></span> returns <span class='code'>none</span>.

A cursor is valid for the value of the sequence that <span class='code'><a href="makecursor-4.html">makeCursor</a>()</span> was called on, and for
the copies of that value. A write to a sequence leaves a value that the cursor is not valid
for, be it an assignment to the sequence or to one of its elements, or an operation that
adds an element or removes one. <span class='code'><a href="readandmovenext-47b.html">readAndMoveNext</a></span> has the precondition that its cursor is
valid for the sequence that the method is called on.

A loop reads its sequence until the loop ends, and nothing may write to the sequence
meanwhile: the behavior of a program is undefined when the body of a loop assigns to the
sequence that the loop visits or to one of its elements, or adds an element to it or
removes one.

## Example

The following example shows how to define a generic function that computes the sum
of the elements of a sequence, and a type that such a function accepts.
```csharp
int sum<S : IEnumerable<int>>(S sequence)
{
    int result = 0;
    for (x in sequence)
        result += x;
    return result;
}

// The integers from `first` up to, but not including, `end`.
struct IntRange : IEnumerable<int>
{
    int first;
    int end;

    // A cursor is the next integer that the range hands out.
    typealias Cursor = int;

    Cursor makeCursor() { return first; }

    Optional<int> readAndMoveNext(inout Cursor cursor)
    {
        if (cursor >= end)
            return none;
        cursor++;
        return cursor - 1;
    }
}

int sumOfExamples()
{
    int values[3] = { 1, 2, 3 };
    return sum(values) + sum(IntRange(0, 4)); // 6 + 6
}
```



<!-- RTD-TOC-START
```{toctree}
:titlesonly:
:hidden:

makeCursor <makecursor-4>
readAndMoveNext <readandmovenext-47b>
```
RTD-TOC-END -->
