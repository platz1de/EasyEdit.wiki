Block Patterns are basic blocks, they just consist out of the name of the block or its numeric ID

Examples: <br>
`stone` <br>
`4` <br>
`red_wool` <br>
`stone:1` <br>

The keyword "hand" represents the block you hold in your hand (or air for items/nothing) and can be used like normal blocks <br>

To add extra data you can also specify full or partial blockstates from bedrock or java edition: <br>
`leaves[persistent_bit=false]` or `oak_leaves[persistence=fase]` - Set dacaying leaves <br>
`sea_pickle[pickles=4]` - Place 4 sea pickles per block <br>
`bamboo[age=1,leaves=large]` - Place thick bamboo blocks with leaves on it <br>

To obtain a blockstate you can use the block info stick (//blockinfo)