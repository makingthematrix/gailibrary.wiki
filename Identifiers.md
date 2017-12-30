Everywhere in the pseudocode here I use strings as ids. It would work in real code if it was only in Rust: then we would be able to compare string references, which is quick. But as soon as the user starts to register new ids dynamically, or through external API, we are foced to compare strings by content. So I think it will make much more sense to have ids as integers and an „Id Catalogue” class to register new strings for ids, and return integers. Each method using ids will have a complementary method using the string equivalent of the id, so the strings will could still be used for better readability in the debug mode.

```
let HEALTH = GAI.ids.register(„health”)
npc.get_s(„health”) // only in debug
npc.get(HEALTH) // in release
```

Also, this way it’s easier to keep ids unique. `FunctionId` and `ValueId` have to be interchangeable anyway (because lazy vals and variables are created with ids equal to ids of function which computed them, but even if `GraphId`s are not interchangeable with them, it’s better to keep them unique and prevent confusion.

It’s easy to see that there will be a lot of operations on sets of ids during GAI calculations. As far as I know Rust supports a small collections library with only the most basic operations on sets possible. For example, adding two sets result in a collection of references to the values, not copies of values. That’s good if we wanted to manipulate bigger data structures, but in this case it just forces us to perform additional operations to obtain a new set of ids. I’m thinking about either finding a better suited crate or implementing one myself, trading universality for simplicity and speed. The number of all ids in GAI will probably never be bigger than a few thousands, so a set and a map could be implemented as vectors. In the case of a set itwould a vector of booleans (if the id is there, the corresponding entry in the vector is true); in the case of a map - a vector of references to values.  