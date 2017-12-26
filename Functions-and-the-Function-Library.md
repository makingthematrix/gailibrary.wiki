In the context of cellular automata functions working on cells are called „roles”. But I thought it might be a bit misleading – in computer games the term „role” may be used to describe other things, like for example NPCs may have different „roles”. So I decided to stick with „functions”, because even though they’re really data structures, most of the time the only important field in the stucture will be the function itself.

```
struct Function {
	id: FunctionId,
	dominion: Vector<CellTypeId> // cell types this function works on
	requires: Vector<ValueId> // a list of values which are required for the function to work
	sets: Vector<ValueId> // a list of values created by the function
	f: (Cell) => Value
}
```

It’s applied to the cell and creates one ore more new entries in the map „results”. The function has access to other cells, which are referenced by the current one, and to its graphs.
The FunctionCatalogue is a map of FunctionId → Function. The „f” itself might be either a Rust function, or a binding to code written in another language. I think mainly about providing API for Lua, as it is one of the most popular scripting languages for computer games, but in the future it could be as well for Scala.

There should be a big utility class with a set of generic functions and thanks to Rust’s closures also a set of function builders.

A function should also be able to delete a field from the cell – an additional list of „toDelete” ids in the cell, perhaps? It would be possible only to delete fields which were dynamically created before, not the ones defined in CellType.
