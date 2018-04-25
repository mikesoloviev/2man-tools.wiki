# Commands

(: **apply** | module | template :)

Applies a template from within the currently running template. 
_this_ means the module from the settings.
```
(: apply | this | upgrade :)
```

***

(: **print** | message-type | message :)

Outputs a message to the standard output.
```
(: print | Info | Migrating - Scaffolding Database :)
```

***

(: **run** | working-folder | command | arguments :)

Executes an external command via OS shell.
```
(: run | $project-folder | dotnet | add package Microsoft.EntityFrameworkCore.Tools :)
```

***

(: **create-folder** | parent-folder | folder :)

Creates a folder (ignored if the folder exists).
```
(: create-folder | $project-folder | Models :)
```

***

(: **delete-folder** | parent-folder | folder :)

Deletes a folder with contained folders and files.
```
(: delete-folder | $app-folder | home :)
```

***

(: **delete-file** | folder | file :)

Deletes a file.
```
(: delete-file | $app-folder/home | home.component.html :)
```

***

(: **edit-create** | folder | file :) content (:)

Creates a file with content.
```
(: edit-create | $app-folder/interfaces | StatusView.ts :)
interface StatusView {
  success: boolean;
}
(:)
```

***

(: **edit-append** | folder | file :) content (:)

Appends new content to a file.
```
(: edit-append | $source-folder | main.ts :)
import 'hammerjs';
(:)
```

***

(: **edit-replace** | folder | file | fragment :) content (:)

Replaces a fragment of a file with new content.
```
(: edit-replace | $client-folder | .angular-cli.json | "styles.css", :)
"styles.css"
(:)
```

***

(: **edit-insert-before** | folder | file | anchor :) content (:)

Inserts new content before an anchor in a file.
```
(: edit-insert-before | $source-folder | index.html | </head> :)
<link href="https://fonts.googleapis.com/icon?family=Material+Icons" rel="stylesheet">
(:)
```

***

(: **edit-insert-after** | folder | file | anchor :) content (:)

Inserts new content after an anchor in a file.
```
(: edit-insert-after | $project-folder | appsettings.Development.json | { :)
"ConnectionStrings": { "DataStore": "server=$server-dev;port=$port-dev;user=$user-dev;password=$password-dev;database=$database-name;" },
(:)

```

***

(: **edit-insert-before-block-end** | folder | file | start-anchor | end-anchor :) content (:)

Inserts new content into the block started with the start anchor before the end anchor.
```
(: edit-insert-before-block-end | $project-folder | Startup.cs | public void ConfigureServices | } :)
services.AddDbContext<DataStore>(options => options.UseMySql(Configuration.GetConnectionString("DataStore")));
(:)
```

***

(: **edit-delete** | folder | file | fragment :)

Deletes a fragment of a file.
```
(: edit-delete | $client-folder | .angular-cli.json | "../node_modules/bootstrap/dist/css/bootstrap.min.css" :)
```

***

(: **transform-sql** | target-type | folder | source-file | target-file :)

Transforms the source file written in [Cross-SQL](./08-Cross-SQL) into a target file in target type SQL.
Currently only 2 target types are supported: _mssql_ and _mysql_.
```
(: edit-delete | $client-folder | .angular-cli.json | "../node_modules/bootstrap/dist/css/bootstrap.min.css" :)
```

***

(: **test-file-exist** | folder | file :)

Tests if the file exists.
```
(: test-file-exist | $project-folder | migrate.sql :)
```

***

(: **test-defined** | setting-key :)

Tests if the setting key is defined (the setting key must not be prefixed with $ in this case).
```
(: test-defined | user-dev :)
```

***

(: **test-value** | setting-key | value :)

Tests if the setting value of this key is equal to value 
(the setting name key not be prefixed with $ in this case).
```
(: test-value | ansi-sql | true :)
```

***

(: **guard** | message-type | message :)

Should follow a _test_ command. 
If the test fails the message is output and the template execution skipped between the _guard_ and next _unguard_ command.
The message-type and message are optional.
```
(: guard | Warning | The migration file migrate.sql not found :)
```
or
```
(: guard :)
```
***

(: **unguard** :)

Marks the point where the template execution resumes if the previous _guard_ fails.
```
(: unguard :)
```


