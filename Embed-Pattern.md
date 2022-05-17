Checks if the block at the current position is near a block of the given type at a higher position<br>
All horizontal sides of the block are checked if they have the block above them. This allows to "embed" the blocks (surround the higher blocks)

See [[Checkblock Pattern]] for more information

Examples:<br>
`embed;grass(...)` - Checks if one of the neighbor higher blocks is grass <br>
`block;quartz_pillar(chiseled_quartz_block)` - Embeds a quartz pillar with chiseled quartz blocks (surrounds the pillars on the floor)