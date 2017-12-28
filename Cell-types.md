Each cell needs an id and a type. They could be stored in the values map, as any other value. It would look more pure from the cellular automata point of view, but it's more practical to keep them separately, as these two identify the cell in GAI and have to be present - a cell without them would make no sense.

The user is able to pre-register cell types. A `CellType` defines required values (but not optional ones), their default initial... values... and the PRNG seed (if needed).
```
struct CellType {
	type: CellTypeId
	values: Map<ValueId, Value> 
	lazyVals: Set<FunctionId>
	randomSeed: Option<Int> // random numbers generator seed
}
```

It does not define variables – these are set to an empty map at the beginning of every iteration and can be populated by functions however they want; and lazy vals in the case of CellType are only functionIds of functions which can be used to compute lazy vals for the cell of the given type.

Later, if we want to create a cell of a given type, we simply call:
```
GAI.createCell(cellId: CellId, cellType: CellTypeId, optionalValuesMap: Map<ValueId, Value>)
```

Why optional values? Consider for example a soldier NPC. It has ammo and health initially set to `Percent(100)`, and it has `position` and `rotation`, but these are different for every soldier, so we can't set them initially in the cell type. Instead we put some artificial values inthe `CellType` (I might want to rethink that in the future) and replace them with the actual position and rotation of the given NPC when creating the cell.
