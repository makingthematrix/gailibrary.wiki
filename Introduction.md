### Main ideas

The first step - and I will be tremendously happy if I achieve only that - is to provide a small library with all the most important tools for Artificial Intelligence in games: data models, graphs (both state diagrams / decision trees, as well as graphs representing maps), operations on sets, and path finding. The library should also simplify the way programmers write logic for non-player characters (NPCs) and the way data is modelled should make it easy to run the functions written by them in parallel.

To achieve that I want to use an idea I learned about during my studies: [cellular automata](https://en.wikipedia.org/wiki/Cellular_automaton). Cellular automata are computational models striving to simulate complex systems of the real world (ecosystems, macroeconomical processes, demographics, city traffic…) by using small, discrete units, interacting with each other. These units are called cells. Each cell consists of data and references to the neighbouring cells. In each computational iteration a function updates the cell’s data, using only the current data of the given cell and its neighbours. The idea is that with a big enough number of small enough cells, and a big enough number of iterations, we are able to simulate processes far more complex than what we programmed. We call it [emergent behaviour](https://en.wikipedia.org/wiki/Emergence) and another idea – mine – is that we can use the same pattern to make decisions for non-player characters in shooter and strategy games, as well as realistically simulate the environment in games like SimCity.

Whoa. I know. That’s a lot. Actually, I don’t have much free time, so by necessity this project has to be small and tackle only the most important issues in Game AI: gathering data about the NPC and its environment, making it easy to write functions which will compute decisions basing on the data, and exposing the results to the user – ie. you, the programmer who uses GAI. I have some more ideas in my mind, and some of them I will share in this article, but I want to focus on delivering a simple, usable tool. Then I would really like to get some feedback from you all, fix bugs, create more utility methods, etc., and only then I will think about expanding it.

### Some remarks

In this article I’m going to use words „parallel” and „concurrent” as synonyms. I’m aware of subtle differences between them, but for all practical reasons they don’t matter much. 

Also, I’m going to use interchangeably terms „agents” and „the player and non-player characters”, simply because the former is shorter. 

Please take note that English is not my native language, so there will be some errors in the text. I will edit the article a few times after publishing it anyway, and hopefully I will be able to fix my mistakes during these edits.

In the text I’m going to use pseudo-code, something in-between Scala and Rust.