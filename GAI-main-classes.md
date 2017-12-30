To access GAI, the game programmer will have to create an object of the `GAI` struct:
```
struct GAI {
  cells: CellRegistry
  cellTypes: CellTypeRegistry
  functions: FunctionRegistry
  graphs: GraphRegistry
  ids: Identifiers
  conf: Configuration
}
```

All the names may stil change, especially these `*Registry` names. I've read once that if a programmer does not know what the object really does, she names it a "manager". It's a bit like this here.  The main object, `GAI`, wraps together "registries", ie. maps of `CellId` to `Cell`, `CellTypeId` to `CellType`, `FunctionId` to `Function`, and `GraphId` to `Graph`. `Identifiers` generates all ids used in these four, and `Configuration` holds configuration data. On top of it, `GAI` provides methods which the programmer uses to setup everything, run iterations, and collect results.

Apart from `GAI` the library will provide a few utility classes with generic functions, function builders, operations on sets, etc. - anything that may make the programmer's work easier. I hope that in the future I will be able to expand these classes with new functions written by others, or by me but because of the feedback I'll get from people using GAI.