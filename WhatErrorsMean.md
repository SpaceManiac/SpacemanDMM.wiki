This is a page for explaining what various errors mean in more depth

## unknown linter setting __SOMETHING__

You're using a `set SpacemanDMM_SOMETHING = 1` directive that either doesn't exist or only exists in a newer version of SpacemanDMM.

## Can't define procs __BLANK__ outside their initial definition

The __BLANK__ directive is only supported in the base/root definition of a proc and you're trying to do it in a child/override of the proc.

## __PROCNAME__ sets SpacemanDMM_should_not_sleep but also sets waitfor = 0

Should not sleep procs are meant to not use any blocking calls, but using `set waitfor = 0` is intended for procs that do use blocking calls, these two things are not compatible.

## __PROCNAME__ sets SpacemanDMM_should_not_sleep but calls blocking built-in(s)

Fairly straight forward, should not sleep procs aren't allowed to call blocking built-ins such as sleep() or input(), it will list where and what is called that are considering blocking calls.

## __PROCNAME__ sets SpacemanDMM_should_not_sleep but calls blocking proc {}

Similar to the previous one except this is where the proc calls a user-defined proc that fails the above test.

## __PROCNAME__ does impure operations

This proc does something that has a lasting effect such as setting non-local vars or sending user output, it will list where each purity-breaking operation is.

## __PROCNAME__ sets SpacemanDMM_should_be_pure but calls a {} that does impure operations

As above, calling a user-defined proc that breaks purity.

## unknown setting __SETTING__

Something is using `set __SETTING__` and __SETTING__ isnt in the byond documentation.

## set __SETTING__ must be 0/1/TRUE/FALSE

## set __SETTING__ must have a string value

## set invisibility must be 0-100

## an override of __PROCNAME__ is missing keyword args / __NUM__ overrides of __PROCNAME__ are missing keyword args

## __TYPE__ redeclares var __VARNAME__

## __TYPE__ overrides final var __VARNAME__

## __TYPE__ overrides private var __VARNAME__

## proc overrides private parent, prohibited by __PROCNAME__

## proc overrides parent, prohibited by __PROCNAME__

