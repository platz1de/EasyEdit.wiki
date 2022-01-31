Patterns can be connected to logical complexes using dots. <br>
These complexes are executed in set order, if a pattern fails to set a block, the - with dots connected - patterns are executed.

`pattern1.pattern2.dirt`
First pattern1 tries to set a block, if it fails, pattern2 ist tested, if it fails as well, the block will be set to dirt. <br>
If no pattern in the chain is valid, no blocks will be set, the target block stays unaffected.

This can be used with [[Logical Patterns|Logical Patterns]] to create your own kind of rules on how to set blocks: <br>
For example if you want to replace all stone with grass and all other blocks to air, you can use <br>
//set `block;stone(grass).air`

Chained constructs are executed from left to right until a valid block is found, otherwise the block will stay unaffected

They can also be used with the default comma notation and are selected randomly, or in combination:
stone,block;stone(dirt).grass,wool - Places either stone, wool or following the pattern described above