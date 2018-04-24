# Commands

***

(: **apply** | module | template :)

Applies a template from within the current template.
```
(: apply | this | upgrade :)
```

***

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

Creates a file with content.
```
(: edit-create | $app-folder/interfaces | StatusView.ts :)
interface StatusView {
  success: boolean;
}
(:)
```

**edit-append**

Appends new content to a file.
```
(: edit-append | $source-folder | main.ts :)
import 'hammerjs';
(:)
```

**edit-replace**

Replaces a part of a file with new content.
```
(: edit-replace | $client-folder | .angular-cli.json | "styles.css", :)
"styles.css"
(:)
```

**edit-insert-before**

Inserts new content before an anchor in a file.
```
(: edit-insert-before | $source-folder | index.html | </head> :)
<link href="https://fonts.googleapis.com/icon?family=Material+Icons" rel="stylesheet">
(:)
```

**edit-insert-after**

Inserts new content after an anchor in a file.
```
(: edit-insert-after | $project-folder | appsettings.Development.json | { :)
"ConnectionStrings": { "DataStore": "server=$server-dev;port=$port-dev;user=$user-dev;password=$password-dev;database=$database-name;" },
(:)

```

**edit-insert-before-block-end**

Inserts new content into the block started with the start anchor before the end anchor.
```
(: edit-insert-before-block-end | $project-folder | Startup.cs | public void ConfigureServices | } :)
services.AddDbContext<DataStore>(options => options.UseMySql(Configuration.GetConnectionString("DataStore")));
(:)
```

**edit-delete**

Deletes a part of a file.
```
(: edit-delete | $client-folder | .angular-cli.json | "../node_modules/bootstrap/dist/css/bootstrap.min.css" :)
```

**test-file-exist**

Tests if the file exists.
```
(: test-file-exist | $project-folder | migrate.sql :)
```

**test-defined**

Tests if the setting is defined (the setting name must not be prefixed with $ in this case).
```
(: test-defined | user-dev :)
```

**guard**

Should follow a _test_ command. 
If the test fails the message is output and the template execution skipped between the guard and next unguard command.
```
(: guard | Warning | The migration file migrate.sql not found :)
```

**unguard**

Marks the point where the template execution resumes if the previous guard fails.
```
(: unguard :)
```


