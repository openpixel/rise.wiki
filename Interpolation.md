## Syntax
The rise interpolation syntax is based on [hashicorp/hil](https://github.com/hashicorp/hil). Be sure to read through the hil readme to understand the basic rules and operators.

## Generic Interpolation

### env(string)

env will return the value of an environment variable

```
export Foo=Bar
${env("Foo")}
Bar
```

## String Interpolation

### upper(string)

upper will convert the supplied string argument to be all uppercase

```
${upper("foo")}
FOO
```

### lower(string)

lower will convert the supplied string argument to be all lowercase

```
${lower("FOO")}
foo
```