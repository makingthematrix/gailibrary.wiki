This is something I had in mind from the very beginning, but it's a complex subject. I want to try implementing it only when the rest of GAI is complete.

[CUDA](https://en.wikipedia.org/wiki/CUDA) is a platform enabling us to use nVidia cards for general-purpose parallel computing. It uses a different approach than when we run concurrent code on CPU. Greatly simplifying things, it's something like that: In our standard approach we run many functions at once, and these functions may access the same data (which, hopefully, is constant). In the CUDA approach, we run one function at once only, but on many data structures. The data structure differ in their values, so the results of the computations will be different for each of them, but the algorithm is one and the same.

In order to use it in GAI the main loop has to be reorganized. Instead of processing cells sequentially, and running functions in parallel, we will functions in sequence, but on all cells at once.

We need a loop which would put cells in GPU. The number of cells does not to have to match the number of cores of course, so that has to be covered as well.
If it’s possible to put all cells at once in GPU, or if we have an abstraction level which hides it from us, we can also do async: Each cell recomputing constantly without waiting for other cells and with its own sleep interval (so this way we can easily simulate ANN). And an optimisation: Cells could stay in their own GPUs, so the references wouldn’t need to be updated (is it possible? is it an issue at all - cells references changing?). And of course on computers without CUDA it should work as a simple loop computing one cell after another in an unordered sequence (so, CPU parallelism still can be used).

In short “core” is for receiving prepared cells from “API”, distributing them on GPU (or launching functions in parallel on CPU), iterating (usually once, but also in longer loops or asynchronously) and exposing results back to “API”.

With CUDA lazy vals are not possible. To use CUDA a function must use only data already in the cell. We could eventually have lazy vals which are computed solely from the other values of the cells, but that’s barely usable (so far).

We need a Configuration object and of its field will be an enum which will tell GAI if we want to use the CUDA approach or a regular approach. The differences are not so big.

1. The regular approach
does not use CUDA at all
use lazy vals as described
temp vars possible, but not advised
the iteration is sequential on cells
if temp vars are not used it is possible to run all the functions in parallel
in fact, basing on „requires” and „sets” fields of Function we may check which functions rely on which and group them in packs which can run in parallel
The two approaches are necessary because the regular one emphasises function parallelism, and the CUDA one emphasises data parallelism. 
Usage of lazy vals means that some of the functions will be called only if certain requirements are met, otherwise there is no need to call them at all. This approach may then be better suited for computers without CUDA.

2. The CUDA approach
if you don’t have CUDA, this one will work as if you have single thread CPU
lazy vals are forbidden (or limited to computation of the given cell’s values)
we divide functions into those which can be run with CUDA (they don’t reference other cells nor graphs) and others
the iteration is on functions; first all not-CUDA functions are called – they are supposed to put the results of their computations in temp vars which then can be used by CUDA functions. Then each CUDA function spreads the cells of its domain on GPU and computes new values for all cells in the same time.
