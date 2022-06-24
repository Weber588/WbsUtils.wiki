# Providers
Providers are a system of configurable numbers and vectors that often allow for self reference in their own configs.

While providers may be a single, static value, the power of providers comes from their ability to be "refreshed", where some event or timing triggers a change in the defined value over time. When a provider is refreshed, it recalculates its value, often based on the previous value. Commonly this is tied to game ticks, so providers will refresh 20 times per second.

There are currently 2 types of providers:
* [Number Providers](##Number-Providers)
* [Vector Providers](##Vector-Providers)

Both Number Providers and Vector providers offer some [Generators](#Generators) and [Functions](#Functions) that allow complex patterns or other custom functionality.

## Number Providers
A [Number Provider](https://github.com/Weber588/WbsUtils/blob/master/src/main/java/wbs/utils/util/providers/NumProvider.java) produces a single number; either a static value or a generator.

To set it to a static, unchanging value, you can specify the provider in the same way as a regular number:
```yaml
num-provider: 5
```
The main use of providers is to utilize a collection of [generators](#Generators) which can be used interchangeably to define how the number changes over time. To use a generator instead of a number, you select the generator to use with a subsection, and then defining its options there.

A simple example of a generator is the Random Generator, which you can [see below](###Random-Generator).

A more interesting example of a number generator is the [Cycle Generator](###Cycle-Generator), which takes a start and end value, and moves from start to end over a given period. The period given is the number of refreshes it takes to complete a full cycle:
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

For example you could use a [Pulse Generator](###Pulse-Generator) to mark a 3d point that floats up and down slowly, and a ping pong generator to move from side to side in the x axis:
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
***

# Generators
Generators, for both Number Providers and Vector Providers, produce numbers/vectors based on 1 or more inputs. Many generators also allow self-reference, enabling you to produce complex functions from basic building blocks.

<details>
<summary>Click to view generators!</summary>
## Num Generators
### Random Generator
Return a random number between `min` and `max`.

**Example:**
```yaml
num-provider:
  random:
    min: 5
    max: 10
```
**Output:** `6, 10, 7, 5, 8`
### Cycle Generator
Move gradually from `start` to `end`, over a period of `period` in a linear fashion.

**Example:**
```yaml
num-provider:
  cycle:
    start: 0
    end: 2
    period: 5
```
**Output:** `0, 0.4, 0.8, 1.2, 1.6, 2, 0, 0.4, 0.8...`
### Ping Pong Generator
The same as a cycle generator, except it goes from `min` to `max` and back again.
**Example:**
```yaml
num-provider:
  cycle:
    min: 0
    max: 2
    period: 5
```
**Output:** `0, 0.4, 0.8, 1.2, 1.6, 2, 1.6, 1.2, 0.8...`
### Pulse Generator
Similar to Ping Pong Generator, except it follows a sine wave rather than a straight line, which appears smoother, and can be used for drawing circles if needed.

**Example:**
```yaml
num-provider:
  cycle:
    min: 0
    max: 2
    period: 5
```
## Vector Generators
### Rotate
Creates a vector perpendicular to an `about` vector (which itself may be a Vector Provider) which rotates over a given period. The vector is always length 1.

**Example:**
```yaml
vector-provider:
  rotate:
    about:
      x: 0
      y: 1
      z: 0
    period: 200
```
</details>

***

# Functions
Functions don't produce numbers or vectors themselves, but accept Number Providers and Vector Providers as arguments, and does some operation on them.

<details>
<summary>Click to view functions!</summary>
## Shared Functions
Shared functions are defined on both Number Providers and Vector Providers, but cannot interoperate between them. With addition, for example, you can add numbers together, or vectors together, but you cannot use them interchangeably.
### Add
Adds any number of Number Providers or Vector Providers together. Any names may be used for the child nodes, as they're order independent.

**Example:**
```yaml
vector-provider:
  add:
    vector1:
      ...
    vector2:
      ...
```
```yaml
num-provider:
  add:
    num1: ...
    num2: ...
```
### Subtract
Subtracts exactly 1 Number Provider or Vector Provider from another. They must be named `a` and `b`, to return `a - b`.

**Example:**
```yaml
vector-provider:
  sub:
    a:
      ...
    b:
      ...
```
```yaml
num-provider:
  sub:
    a: ...
    b: ...
```
### Multiply
Multiplies any number of Number Providers or Vector Providers together. Any names may be used for the child nodes, as they're order independent.

**Example:**
```yaml
vector-provider:
  mul:
    vector1:
      ...
    vector2:
      ...
```
```yaml
num-provider:
  mul:
    num1: ...
    num2: ...
```

## Num Functions
### Absolute Value
Accepts a Number Provider and returns the absolute value (i.e. the positive version, so +2 remains +2, but -2 becomes +2).

**Example:**
```yaml
num-provider:
  abs:
    num-provider: ...
```
### Clamp
Takes a Number Provider `value` and clamps it between a `min` and `max` value. 
* If `value` is greater than `max`, then `max` is returned. 
* If `value` is between `min` and `max`, then `value` is returned.
* If `value` is less than `min`, then `min` is returned.

**Example:**
```yaml
num-provider:
  clamp:
    min: 5
    max: 10
    value: ...
```
### Divide
Divides exactly 1 Number Provider by another. They must be named `a` and `b`, to return `a ÷ b`.

**Example:**
```yaml
num-provider:
  div:
    a: ...
    b: ...
```
### Max
Takes any number of number providers and returns the **highest** value out of all of them.

**Example:**
```yaml
num-provider:
  div:
    a: ...
    b: ...
    ...
```
### Min
Takes any number of number providers and returns the **lowest** value out of all of them.

**Example:**
```yaml
num-provider:
  div:
    a: ...
    b: ...
    ...
```
### Modulo
Accepts exactly 2 values and returns the first, modulo the second. They must be named `a` and `b`, to return `a % b`.

**Example:**
```yaml
num-provider:
  mod:
    a: ...
    b: ...
```
## Vector Functions
### Cross Product
Accepts exactly 2 values and returns their cross product. They must be named `a` and `b`, to return `a × b`.

**Example:**
```yaml
vector-provider:
  cross:
    a: 
      ...
    b: 
      ...
```
### Normalise
Accepts a vector provider `value` and returns the same vector with length 1.

**Example:**
```yaml
vector-provider:
  normalise:
    value:
      ...
```
</details>