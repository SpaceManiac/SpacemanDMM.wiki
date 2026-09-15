## Core
Core updates apply to all components.

* Remove special handling of files named `tgstation.dme`. If the wrong `.dme` is loaded now, set `environment` in `SpacemanDMM.toml`.
* Parse for-key-value loops (by ZeWaka, #447, and LemonInTheDark, #469).
* Fix panic on out-of-range bitshifts in constant evaluation.
* Fix empty variadic macros dropping the LHS of a `##` token paste (by harry, #471).
* Fix preprocessor `fexists` giving inaccurate results on `.dme` paths outside the working directory (by ZeWaka, #478).
* Mark `vector()` as a constant constructor (by LemonInTheDark, #468).
* Add builtins:
  * `/icon/proc/RscFile` and `/sound/proc/RscFile` (#416).
  * `/world/var/process` (by forgman6, #456).
* Optimize parsing by interning keywords and other builtin strings.
* Fix cases where converting tokens back to source code resulted in unparseable code.

## Language Server

* Fix go-to-definition failing on variables named `list`, `alist`, `input`, `locate`, and `pick`.
* Allow range folding on `#region`/`#endregion` keywords in comments (by ZeWaka, #474).
* Show values of `__FILE__` and `__LINE__` on hover (by Cyberboss, #358).
* Add hover and go-to-definition for `/typepath::variable` syntax (by ZeWaka, #477).
* Object Tree browser: Optimize and enable by default.
* Object Tree browser: Distinguish constants from fields and functions and constructors.

### Debugger

* Update to Auxtools debug server v2.3.8.
* Change the default debug engine to Auxtools. Extools is deprecated since 2021 and support will be removed in a future version.

## DreamChecker

* Improve "unreachable code" warnings to handle `continue` and `break` (by LemonInTheDark, #475).
* Add `SpacemanDMM_should_not_call_parent` opt-in warning (by Absolucy, #455).
* Add new `SpacemanDMM_should_not_sleep` modes, configured by setting `dreamchecker.sleep_analysis_version`:
  * `sleep_analysis_version = 1` is the old default.
  * `sleep_analysis_version = 2` catches many more cases but has false positives (by CabinetOnFire and Cyberboss, #472).
  * `sleep_analysis_version = 3` catches a few more cases than `1` but has many fewer false positives than `2`, and is the new default (by ZeWaka, #479).
* Add flag definitions for `filter(type="displace")` (by Krashly, #445).
* Add warning for using the indexing operator on types without `proc/operator[]` (by LemonInTheDark, #397).
* Add warning for `list.Find()` with no arguments (by ZeWaka, #460).

## dmm-tools

* Fix loading `.dmi` icon states with backslashes or quotes in their name, such as in fonts.
* Add `icon-smoothing-2025` render pass to reflect tgstation's newest system (by Absolucy, #454).
* Optimize blitting somewhat.
