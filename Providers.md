Providers are a system of configurable numbers and vectors that often allow for self reference in their own configs.

While providers may be a single, static value, the power of providers comes from their ability to be "refreshed", where some event or timing triggers a change in the defined value over time. When a provider is refreshed, it recalculates its value, often based on the previous value. Commonly this is tied to game ticks, so providers will refresh 20 times per second.

There are currently 2 types of providers:
* [Number Providers](##Number-Providers)
* [Vector Providers](##Vector-Providers)

Both Number Providers and Vector providers offer some [[Generators|Provider Generators#Generators]] and [[Functions|Provider Functions#Functions]] that allow complex patterns or other custom functionality.

## Number Providers
A [Number Provider](https://github.com/Weber588/WbsUtils/blob/master/src/main/java/wbs/utils/util/providers/NumProvider.java) produces a single number; either a static value or a generator.

To set it to a static, unchanging value, you can specify the provider in the same way as a regular number:
```yaml
num-provider: 5
```
The main use of providers is to utilize a collection of [[generators|Provider Generators]] which can be used interchangeably to define how the number changes over time. To use a generator instead of a number, you select the generator to use with a subsection, and then defining its options there.

A simple example of a generator is the Random Generator, which you can [[find here|Provider Generators#Random-Generator]].

A more interesting example of a number generator is the [[Cycle Generator|Provider Generators#Cycle-Generator]], which takes a start and end value, and moves from start to end over a given period. The period given is the number of refreshes it takes to complete a full cycle:
```yaml
num-provider:
  cycle:
    min: 5
    max: 10
    period: 200
```
This will start at 5, and slowly move to 10 in a smooth fashion, before slowly moving back to 5 again, and repeating. Notice that we've specified period as 200 - this means it will take 200 refreshes to go from 5 to 10, so you'll start with 5.0025, then 5.005, 5.0075, 5.01, and so on. This may seem like a lot, but if this was used every tick (i.e. 20 times per second), this would take 10 seconds to get from 5 to 10, before jumping back to 5 again.
## Vector Providers
A [Vector Provider](https://github.com/Weber588/WbsUtils/blob/master/src/main/java/wbs/utils/util/providers/VectorProvider.java) produces a vector of x, y, z; either as a static value or a generator.

To set it to a static, unchanging value, you can specify the provider in the same way as a regular vector:
```yaml
vector-provider:
  x: 0
  y: 1
  z: 0
```

Vector providers are essentially 3 Number Providers - one each for x, y, and z. This means you can vary the vector components individually.

For example you could use a [[Pulse Generator|Provider Generators#Pulse-Generator]] to mark a 3d point that floats up and down slowly, and a ping pong generator to move from side to side in the x axis:
```yaml
vector-provider:
  x:
    pingpong:
      min: 0
      max: 10
      period: 200
  y:
    pulse:
      min: -0.5
      max: 0.5
      period: 15
  z: 0
```