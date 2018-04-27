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

### Predefined settings

**HOME**: The project folder.

**PROJECT**: The project name -- currently the last part of the project folder path.

**DATABASE**: The database name -- currently the project name in lower case.

To include a predefined setting into a property add _$_ prefix (see example below).

### Settings example

```INI
[any]
module = basicmysql
project-name = $PROJECT
database-name = $DATABASE

project-folder = $HOME
client-folder = $HOME/ClientApp
source-folder = $HOME/ClientApp/src
app-folder = $HOME/ClientApp/src/app

server-dev = localhost
port-dev = 3306
user-dev = root
password-dev = mapleace

[windows]
mysqlsh = C:/Program Files/MySQL/MySQL Shell 1.0/bin/mysqlsh
```

### Comments

The lines started with `;` or `#` are treated as comments.