These Patterns allow control over when to set certain blocks

\<argument> - required Argument<br>
[argument] - optional Argument<br>
patterns - children patterns, can be separated by a comma

Pattern | Description
---|---
[[block;\<block>(patterns)\|Checkblock Pattern]] | Executes Patterns if the block is the same as the specified block (like in //replace)
[[solid(patterns)\|Solid Pattern]] | Executes Patterns if the block is not an air-like block (ignored in config)
[[above;\<block>(patterns)\|Above Pattern]] | Executes Patterns if the block is above the specified block
[[around;\<block>(patterns)\|Around Pattern]] | Executes Patterns if the block is next to the specified block in horizontal direction
[[horizontal;\<block>(patterns)\|Horizontal Pattern]] | Executes Patterns if the block is next to the specified block
[[below;\<block>(patterns)\|Below Pattern]] | Executes Patterns if the block is below the specified block
[[not(condition(patterns))\|Not Pattern]] | Executes Patterns of next Pattern is false (only works when nested)
[[odd;\[x];\[y];\[z](patterns)\|Odd Pattern]] | Executes Patterns if the block is at odd coordinates at x, y and z Axis, the x, y and z can be left out (only given ones will be checked)
[[even;\[x];\[y];\[z](patterns)\|Even Pattern]] | Executes Patterns if the block is at even coordinates (see odd for more info)
[[divisible;\<number>;\[x];\[y];\[z](patterns)\|Checkblock Pattern]] | Executes Patterns if the block is at coordinates which are divisible by the given number (see odd for more info)
[[walls;\[thickness\](patterns)\|Wall Pattern]] | Executes Patterns if the block is one of the walls of the selection
[[sides;\[thickness\](patterns)\|Side Pattern]] | Executes Patterns if the block is one of the sides of the selection (walls + bottom and top)
[[center(patterns)\|Center Pattern]] | Executes Patterns if the block is in the center of the selection
[[embed;\<block>(patterns)\|Embed Pattern]] | Executes Patterns if the block is around a higher specified block