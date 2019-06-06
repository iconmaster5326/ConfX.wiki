# ConfX features

* Typed - Validation is a breeze, and can generally be done by programs other than the one that consumes the configuration file.
* Human readable - Every option can come with a description. The format is a simple text-based format easy for humans to read and write.
* Computer readable - The metadata attached to options can be used to build computer programs to show GUIs to the user or otherwise manipulate programmatically. And, again, by any program, not just the one consuming the configuration!

# Format Specification

The standard file extension for ConfX files is, sensibly, `.confx`.

ConfX is a text format, with one entry per line. Whitespace is trimmed from each line. Lines can either be:
* A line starting with a `#`: a comment, which is ignored
* A line starting with a `!`: a command
* Any other line: A configuration option value

Values can span multiple lines by using `(` and `)`; whitespace between these are not trimmed. Special characters can be escaped with `\` as you would expect.

## Creational commands

* `!option` - create an option
* `!category` ... `!end` - create a category, a position-independent section
* `!group` ... `!end` - create a group, a position-dependent section
* `!define` - create a new type

## Decorator commands

Decorator commands annotate a creational command (or the entire file, if before any creational commands).

* `!id`
* `!name`
* `!desc`
* `!type`
* `!default`
* `!enabledIf`
* `!disabledIf`

## Types

* `string`
* `int`
* `float`
* `bool`
* `multiline`
* `list`
* `table`
* `enum`

# Example

```
# Here's an example file.

!id settings
!name Settings
!desc Here's the settings page!

!option showAll
!name Show Everything
!desc Would you like to see all?
!type bool
!default false
true

!option showMore
!name Show Even More
!desc More... MORE...
!type bool
!default false
!enabledIf settings.showAll
false

!category email
    !name Email Settings
    !desc mr. email, e me a mail
    
    !option address
    !desc Your email address.
    !type email
    iconmaster5326@github.com
    
    !option blacklist
    !desc Blocked addresses.
    !type list(string) multiline
    a@b.c
    d@e.f
    
    !option signature
    !desc Appended to the end of every message.
    !type multiline
    # note how we preserve the leading whitespace here
    (    - Sincerely,
    Dave)
!end

!option lineEndings
!type enum
!enum.values cr lf crlf
!default lf
crlf

!define maybe enum
!enum.values maybe yes no

!option pluginSettings
!desc Settings for various plugins that don't use ConfX.
!type table(string,settings.maybe)
!table.unique 1
settingA maybe
settingB yes
settingC no
```