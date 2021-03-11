## DM Language
DM language updates apply to all components.

- Improve memory usage of parser significantly (about 45% for /tg/station13).
- Add 514 builtins support (by ZeWaka, #240)
- Add new particle variable added by 514.1547 (by ZeWaka, #246)
- Add new 514.1549 features and increment DM version constants to match (by spookydonut)

## Language Server v1.4.1 <!-- was 1.4.0 -->
- No specific changes.

## Debugger
- Add [Auxtools] debugging support (by Willox, #230).

[Auxtools]: https://github.com/willox/auxtools

## dmdoc v1.4.0 <!-- was 1.3.0 -->
* Types, global procs, and global vars are now always included in the module tree as well.
* The module tree will start with the first level (usually "code") expanded.
* The `dmdoc.index_file` configuration option can be used to specify a file to be used as the documentation's index page.

## DreamChecker v1.7.0 <!-- was 1.6.0 -->
- Fix "should not sleep" to catch `world.Export` and `world.Import` (by spookydonut, #216)
- Add warning for `return x` in spawn context (by pali6, #228)
- Add `repeat` from ripple filter to animate() parameter list
- Fix flag values for filters (by ZeWaka, #243)
- Add detection of sleeping client procs (by spookydonut, #252)
- Fix missing detection of world `Import()`/`Export()` calls (by spookydonut, #252)

## DMM-Tools v1.3.1 <!-- was 1.3.0 -->
- No specific changes.