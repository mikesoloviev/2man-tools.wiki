# Commands

**apply**

Applies a template from the current template.
```
(: apply | upgrade :)
```

**print**

Outputs a message to the standard output.
```
(: print | Info | Migrating - Scaffolding Database :)
```

**run**

Executes an external command via OS shell.
```
(: run | $project-folder | dotnet | add package Microsoft.EntityFrameworkCore.Tools :)
```

**create-folder**

Creates a folder (ignored if the folder exists).
```
(: create-folder | $project-folder | Models :)
```

**delete-folder**

Deletes a folder with contained folders and files.
```
(: delete-folder | $app-folder | home :)
```

**delete-file**

Deletes a file.
```
(: delete-file | $app-folder/home | home.component.html :)
```

**edit-create**

**edit-append**

**edit-replace**

**edit-insert-before**

**edit-insert-after**

**edit-insert-before-block-end**

**edit-delete**

**test-exist-file**

**test-defined**

**guard-next**

**guard-rest**
