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

## Number Functions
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