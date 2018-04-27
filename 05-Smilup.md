# Smilup

**_Smilup_** is a simple markup language designed to simplify 
the execution of OS shell commands and the command-line editing 
of source files in HTML, CSS, C#, TypeScript, and SQL.

### Example of a _Smilup_ element

```LISP
(: edit-append | folder | file :)
text
(:)
```

`(:` and `:)` are the open and close tags of a _Smilup_ command.

`|` is the separator of the command's fields.

`(:)` is the end-of-text tag. It is needed only for the commands
which manipulate text. Everything between the _Smilup_ command
and this tag is treated as text to be created, appended, or inserted.

### Context

The context for execution of a _Smilup_ template is 
the properties from the [settings](./07-Settings) file.

Any property can be included into the template by
prefixing it with _$_.

For example, if the _user-dev_ is defined in settings like this:
```
user-dev = root
```
then it can be included into _Smilup_ template like this:
```
(: print | Info | The DB user is: $user-dev :)
```
