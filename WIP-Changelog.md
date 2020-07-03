## DM Language
DM language updates apply to all components.

* Improve I/O speed by buffering entire files during parsing
* Speed up object tree traversal during parsing
* Fix `;` in proc parameters causing parse failure (by Cyberboss, #176)
* Add missing opacity var to /mutable_appearance (by spookydonut)
* Fix interpolated strings always being assumed to be truthy (#180)
* Improve builtins around `bounds` vars, `/image` vars (#184, #186)
* Fix precedence for bitwise operations (by mloc, #197)

## Language Server v? <!-- was 1.2.2 -->
* Format procpath variables in debugger
* Add Globals alongside Arguments and Locals in debugger
* Supply `stddef.dm` source when stepped into
* Fix "go to definition" not working for relative-pathed proc argument types (#190)

## dmdoc v? <!-- was 1.2.1 -->

## DreamChecker v1.5.0 <!-- was 1.4.0 -->
* Emit error when proc is defined multiple times (by willox, #181)
* Fix sleep/purity checks failing to cross `parent_type` boundaries in some situations
* Add `--parse-only` flag which skips most lints
* Fix sleeping code under `spawn()` triggering "should not sleep" lints (by Cyberboss, #177)

## DMM-Tools v? <!-- was 1.1.2 -->
* Remove `check` subcommand in favor of `dreamchecker --parse-only`