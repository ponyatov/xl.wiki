# Porting

1. implement class hierarchies from [[node types]], looking closer to [[Node]] base class implements generic tree storage and operations
2. [step 2](https://github.com/ponyatov/xl/tree/step2) write parser which able to parse simple numbers (I used [PLY library](https://www.dabeaz.com/ply/))
```
// comment
-01 +02.30 -0.4e+05 0xDeadBeef 0b1101
```
to trees
```
<name:->
	<integer:1>

<name:+>
	<real:2.3>

<name:->
	<real:40000.0>

<name:0xDeadBeef>

<name:0b1101>

```