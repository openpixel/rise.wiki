## Syntax
The rise interpolation syntax is based on [hashicorp/hil](https://github.com/hashicorp/hil). Be sure to read through the hil readme to understand the basic rules and operators.

## Generic Interpolation

### env(key)

- key: _string_

env will return the value of an environment variable

```
export Foo=Bar
${env("Foo")}
Bar
```

## String Interpolation

### upper(value)

- value: _string_

upper will convert the supplied string argument to be all uppercase

```
${upper("foo")}
FOO
```

### lower(value)

- value: _string_

lower will convert the supplied string argument to be all lowercase

```
${lower("FOO")}
foo
```

### join(sep, items)

- sep: _string_
- items: _list_ of type _string_

join will each value in `items` with the value `sep`

```
${join(",", "${list("Foo", "Bar")}")}
Foo,Bar
```

### replace(original, old, new, count)

- original: _string_
- old: _string_
- new: _string_
- count: _int_

replace will replace `count` occurrences of `old` with `new` in `original`.
If `count` is -1, it will replace all occurrences.

```
${replace("!!!hello!!!", "!", "", -1)}
hello
```

### split(s, sep)

- s: _string_ the string to perform splitting on
- sep: _string_ the separator that represents the character to split on

split `s` into substrings separated by a `sep`.

```
${split("foo,bar", ",")}
[foo, bar]
```

## List Interpolation

### list(items, ...)

- items: 0 or many arguments of any type

translates the provided items into a list

```
${list("Foo", "Bar")}
[Foo, Bar]
```

### concat(list, otherlists, ...)

- list1: _list_ the first list to concat
- otherlists: _list_ 0 or many other lists to concat

combines multiple lists into a single list

```
${concat("${list("foo", "bar")}", "${list("flip", "flop")}")}
[foo, bar, flip, flop]
```

## Map Interpolation

### map(key, value, ...)

- key: _string_
- value: any type

translates the provided key/values into a map. There must be even amount of arguments, and every key argument must be a string.

```
${map("foo", "bar")}
{"foo": "bar"}
```

### has(map, key)

- map: _map_
- key: _string_

returns if the provided key exists in map.

```
${has("${map("foo", "bar")}", "foo")
true
```

## Math Interpolation

### max(numbers, ...)

- numbers: 0 or many floats to find the max from

will find the largest number in the provided list

```
${max(3, 40, 2)}
40
```

### min(numbers, ...)

- numbers: 0 or many floats to find the min from

will find the smallest number in the provided list

```
${min(3, 40, 2)}
2
```