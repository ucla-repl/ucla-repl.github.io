# RePL Reading List

## Query Languages

[Object Identity as a Query Language Primitive](https://dl.acm.org/doi/10.1145/290179.290182)\
[Applications of Alfred Tarski’s Ideas in Database Theory](https://doi.org/10.1007/3-540-44802-0_2)\
[Tarski’s Influence on Computer Science](https://doi.org/10.2168/LMCS-2(3:6)2006)\
[Tagging as an Alternative to Object Creation](https://www.academia.edu/download/105953480/Tagging_as_Alternative_to_Object_Creation.pdf)\
[Implementation of a Graph Oriented Query Language: IUGQL](https://hdl.handle.net/2022/34212)\
[FO3 and the Algebra of Binary Relations](https://databasetheory.org/node/94)\

## System Architecture

[Everything You Always Wanted to Know about Compiled and Vectorized Queries but Were Afraid to Ask](https://doi.org/10.14778/3275366.3275370)\

When designing a new DB, one important decision to make is whether to implement a *compiled* query engine
 or a *vectorized* one.[^1]
Two of the best systems out there exemplify both architectures:
 DuckDB is vectorized, while Umbra is compiled.
The paper explains the pros and cons of each option very clearly,
 but some background knowledge is needed to understand why they are needed in the first place.
One can get that through a simple thought excercise: the most naive way to implement
 a query engine is to implement relational algebra operators *literally*,
 i.e., each operator consumes and produces relations.
That of course can be expensive, as intermediate relations are usually too large
 to fit in the CPU cache, so they'd be written to memory, only to be consumed
 by the next operator.
So an improvement over that is the *iterator model*: each operator implements a `next()`
 method which returns a new row every time it's called,
 and the operator itself calls `next()` on its children to get the next input row.
This way, query execution proceeds in a streaming fashion without materializing intermediates.
However, because the query is received at run time, an operator can't know what children it has
 statically at compile time, so all these `next()` calls are dynamic dispatches which add significant
 overhead.
Query compilation therefore eliminates this overhead by just-in-time compiling the query to turn
 the dynamic dispatches static;
 vectorization amortizes the dispatch overhead, by implementing `next_batch()` instead so
 each operator processes a batch of values per call.

[^1]: There are systems that incorporate both compilation and vectorization, but the core of such a system usually still follows one paradigm.


[Umbra: A Disk-Based System with In-Memory Performance](https://vldb.org/cidrdb/2020/umbra-a-disk-based-system-with-in-memory-performance.html)\
[MonetDB/X100: Hyper-Pipelining Query Execution](https://www.cidrdb.org/cidr2005/papers/P19.pdf)\
[Data Page Layouts for Relational Databases on Deep Memory Hierarchies](https://dl.acm.org/doi/10.1007/s00778-002-0074-9)\

## Query Compilation

[Efficiently Compiling Efficient Query Plans for Modern Hardware](https://doi.org/10.14778/2002938.2002940)\
[How to Architect a Query Compiler](https://doi.org/10.1145/2882903.2915244)\
[Push versus Pull-Based Loop Fusion in Query Engines](https://doi.org/10.1017/S0956796818000102)\
[How to Architect a Query Compiler, Revisited](https://doi.org/10.1145/3183713.3196893)\
[JIT Compiling Code in 5μs](https://malisper.me/jit-compiling-code-in-5-us/)\
[Copy-and-Patch Compilation: A Fast Compilation Algorithm for High-Level Languages and Bytecode](https://doi.org/10.1145/3485513)\
[A Short Cut to Deforestation](https://doi.org/10.1145/165180.165214)\
[Stream Fusion: From Lists to Streams to Nothing at All](https://doi.org/10.1145/1291151.1291199)\
[Stream Fusion, to Completeness](https://doi.org/10.1145/3009837.3009880)\

## Parallelism

[Morsel-Driven Parallelism: A NUMA-Aware Query Evaluation Framework for the Many-Core Age](https://dl.acm.org/doi/10.1145/2588555.2610507)\
[Heartbeat Scheduling: Provable Efficiency for Nested Parallelism](https://doi.org/10.1145/3192366.3192391)\
[The Best Multicore-Parallelization Refactoring You’ve Never Heard Of](https://doi.org/10.48550/ARXIV.2307.10556)\
[Fine-Grained Parallelism with Sub-Nanosecond Overhead in Zig](https://github.com/judofyr/spice)\

## Transactions

[Transaction Repair: Full Serializability without Locks](https://arxiv.org/abs/1403.5645)\
[An Introduction to Bε-Trees and Write-Optimization](https://www.usenix.org/publications/login/oct15/bender)\
[A Critique of Snapshot Isolation](https://dl.acm.org/doi/10.1145/2168836.2168853)\
