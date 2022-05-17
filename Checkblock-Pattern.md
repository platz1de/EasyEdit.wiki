Checks if the block at the current position is of the given type

Examples:<br>
`block;red_wool(...)` - Checks if the block is red wool<br>
`block;wool(...)` - Checks if the block is any type of wool (allows all colors)

Some blocks like `stone` or `wool` always are intepreted as a group (they don't have a clear differentiation), if you only want stone and not stone-like blocks (granite and diorite) to be affected add a "#" infront of the block

Example:
`block;stone(...)` - Allows all types of stone<br>
`block;#stone(...)` - Only allows stone itself