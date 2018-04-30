# Settings

The **2MAN Tools** application settings are located in the 
[settings.ini](https://github.com/mikesoloviev/2man-tools/blob/master/2mantools/2mantools/settings.ini)
file in the application directory

The settings form the execution [context](./05-Smilup#context) 
for a _Smilup_ template.

### OS selector

The settings can be separated into several groups by putting the group name in square brackets.
The settings within the group apply only if the OS, where the **2MAN Tools** runs,
is selected by the group -- unless the group is `[any]`.

The following groups are supported: `[any], [windows], [macos], [unix]`

### Predefined settings and functions

**$HOME**: The project folder path.

**$$LAST()**: The LAST function takes the last part of the path, 
(e.g. the project name can be defined as the last part of the project folder path).

**$$LOWER()**: The LOWER function converts the parameter into lower case,
(e.g. the database name can be defined as the lower case conversion of the project name).

### Settings example

```INI
[any]
module = basicmysql

project-folder = $HOME
client-folder = $HOME/ClientApp
source-folder = $HOME/ClientApp/src
app-folder = $HOME/ClientApp/src/app

project-name = $$LAST($project-folder)
database-name = $$LOWER($project-name)

server-dev = localhost
port-dev = 3306
user-dev = root
password-dev = mapleace

[windows]
mysqlsh = C:/Program Files/MySQL/MySQL Shell 1.0/bin/mysqlsh
```

### Comments

The lines started with `;` or `#` are treated as comments.