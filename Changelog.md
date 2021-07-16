# Changelogs
## v1.0
### Initial release 
### v1.0.1
- Fix selections being active in different levels
  - this produced problems when loading chunks
- Fix undo in non-default levels
- Fix move on chunk borders
- Fix crash when editing levels depending on ItemFactory

## v1.1
New Features:
- cylinders
  - hollow cylinders
  - cylinder brushes
- dynamic blocks (ignore Meta if used in block comparisons)
- center pattern
- wall pattern
- sides pattern

Commands:
- Implement count command
- Implement extinguish command
- Implement walls command
- Implement sides command
- Implement status command
- Implement cancel command
- Implement benchmark command
- Position commands now accept coordinates
  - Send selected coordinates with message

Bug Fixes:
- Fix brushes activating when breaking blocks
- Fix various problems when pasting
- Fix problems causing a crash when undoing
- Fix a lot of edge-cases creating problems when copying & pasting
- Fix stacked cube being mirrored when stacking in negative direction
- Fix stacked cube crashing when crossing chunk borders
- Move double chests correctly

Performance Optimizations:
- Custom serialisation
- Implement selection splitting to more selection types
  - spheres & hollow spheres
  - cylinder & hollow cylinders
  - undo & redo
  - paste & insert
- Wait a tick before some actions to allow the server to tick normally
- Inject chunks directly without loading old ones first
  - decreases needed time to set Chunks by about 90%
- Only save edited chunks & pass necessary ones between treads
  - decreases saved chunks per operation from 25 to 9