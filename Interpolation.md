## Syntax
The rise interpolation syntax is based on [hashicorp/hil](https://github.com/hashicorp/hil). Be sure to read through the hil readme to understand the basic rules and operators.

## Generic Interpolation

### env

env will return the value of an environment variable

#### Example

```
${env("Foo")}
```