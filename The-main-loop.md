End-conditions:
1. #iterations (a special case = 1)
2. A statistics check (average of a value, min/max, a distribution coefficient in or out of the given interval, etc)
3. an external interruption (delayed to the end of the iteration)
* We need a good statistics library

Also it would be nice to be able to create intervals between two consecutive iterations: 
1. A constant interval between the end of one iteration and the start of another.
2. A constant time between two starts - the interval is computed basing on how much time an iteration took. May cause an exception if the iteration time is larger than the time expected between iterations.