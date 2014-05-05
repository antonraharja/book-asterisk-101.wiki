# Dialplan's patterns

## Rules

- Pattern should start with an underscore
- Pattern use special characters to identify matches
- ```X``` match with 1 number, from 0 to 9
- ```Z``` match with 1 number, from 1 to 9
- ```N``` match with 1 number, from 2 to 9
- ```.``` (a dot) match with 1 character or more
- ```[123]``` is an example of a match for 1 character with number 1, 2 or 3

## Examples

Examples | Descriptions
-------- | ------------
55XX     | match only with 55XX
_55XX    | match with 5500 to 5599
_55XX.   | match with 55XX and more characters behind
_9NX.    | match with 920 and more characters behind
