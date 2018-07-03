# Project's styleguide

## Data structures

* Don't use `Set`, `Map`, `WeakMap`, `WeakSet` objects
* Don't use `Iterators`
* Don't use `Symbols`

In next major updates we will rewrite all structures to Set, Map etc, but not now

* Use consts
* Use let

Don't use vars, instead use let (but prefers consts)

## Function declaration

* Don't use `Function` object as constructor
* Don't use `function` keyword

* Use unnamed arrow functions with assigning it to const

### Don't
```
const new Function() {}
function myFunc() {}
```

### Do
```
const myFunc = () => {}
```

## Arrays

* Don't use Array.constructor
* Don't use Array.from
* Don't use Array.push
* Don't use Array.pop
* Don't use Array.unshift
* Don't use Array.shift 
* Don't use Array.concat 

Instead use `...` spread operators to modify array (strictly not modify but create new)

### Don't
```
const array = new Array();
```

### Do
```
const array = [];
```

## Creating names

* `camelCase` for const and let declaration
* `UppercasedCamelCase` for class
* `UPPERCASED_SNAKE_CASE` for const string or number const

Don't
```
class myClass { }
const pi_number = 3.14;
```

Do
```
class MyClass {}
const PI_NUMBER = 3.14 // best is Math.PI
```

WORK IN PROGRESS
