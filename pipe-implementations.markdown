# Pipe Implementations
We provide several implementations of a pipe to enable you building an analysis that is correct w.r.t. concurrency issues and that is as fast as possible.


## Intra-Thread Pipe vs. Inter-Thread Pipe

TODO

## Unbuffered vs. Fixed/Growable Buffered Pipe

TODO

## Ordered vs. Unordered Pipe

TODO

## Available Pipe Implementations

|Implementation|intra/inter|unbuffered/fixed-buffered/growable-buffered|ordered/unordered|
| -------- | -------- | -------- | -------- |
|`SingleElementPipe`|intra|unbuffered|ordered|
|`OrderedGrowableArrayPipe`|intra|growable|ordered|
|`SpSc`|inter|fixed-buffered|ordered|
|...|...|...|...|

We provide the pipe implementations `SingleElementPipe` and `OrderedGrowableArrayPipe` to connect two stages executed within the same thread.
The former allows to hold only one single element, while the latter can hold an arbitrary number of elements.
While the former is faster than the latter, the latter can buffer more than one element.

We provide the pipe implementation `SpSc` to connect two stages executed within two different threads.
Although this implementation is slower than the unsynchronized versions above, it utilizes the latest insights of inter-thread synchronization and thus reduces the overhead to a minimum.
For example, this implementation is lock-free, cache-aware, and reading an element does not cost any overhead on x86 processor architectures.