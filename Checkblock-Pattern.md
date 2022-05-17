Checks if the block at the current position is of the given type

Examples:<br>
`block;red_wool(...)` - Checks if the block is red wool<br>
`block;wool(...)` - Checks if the block is any type of wool (allows all colors)

Some blocks like `stone` or `wool` always are intepreted as a group (they don't have a clear differentiation), if you only want stone and not stone-like blocks (granite and diorite) to be affected add a "#" infront of the block

Example: <br>
`block;stone(...)` - Allows all types of stone<br>
`block;#stone(...)` - Only allows stone itself

If "solid" is used as block, only non-nature blocks are affected <br>(WARNING: Contrary to the name, this does not mean the block is solid). <br>
These blocks can be configured in the config (normally everything except leaves, fluids & plants)