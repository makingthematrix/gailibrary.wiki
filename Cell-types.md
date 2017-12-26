Each cell needs an id and a type. They can be either stored in the fields map, or as separate constants. The first is more pure from the cellular automata point of view, but the second is more practical. It might also help with error reporting system. For example, functions rely on that the given cell has values they use. 
The user is able to pre-register cell types. A CellType defines required values (but not optional ones), their default initial… values… and the PRNG seed (if needed).
```
struct CellType {
	type: CellTypeId
	values: Map<ValueId, Value> 
	lazyVals: Set<FunctionId>
	randomSeed: Option<Int> // random numbers generator seed
}
```
It does not define variables – these are set to an empty map at the beginning of every iteration and can be populated by functions however they want; and lazy vals in the case of CellType are only functionIds of functions which can be used to compute lazy vals for the cell of the given type.