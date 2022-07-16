Generators, for both Number Providers and Vector Providers, produce numbers/vectors based on 1 or more inputs. Many generators also allow self-reference, enabling you to produce complex functions from basic building blocks.

## Number Generators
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
  ping-pong:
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
  pulse:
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