# Settings

The **2MAN Tools** application settings are located in the 
[settings.ini](https://github.com/mikesoloviev/2man-tools/blob/master/2mantools/2mantools/settings.ini)
file in the application directory

The settings form the execution [context](./05-Smilup#context) 
for a _Smilup_ template.

### Predefined Settings

**HOME**: The project folder.

**NAME**: The project name -- currently the last part of the project folder path.

**BASE**: The database name -- currently the project name in lower case.

To include a predefined setting into a property prefix it with $ (see example below).

### Settings Example

```
module = basicmysql
project-name = $NAME
database-name = $BASE

project-folder = $HOME
client-folder = $HOME/ClientApp
source-folder = $HOME/ClientApp/src
app-folder = $HOME/ClientApp/src/app

server-dev = localhost
port-dev = 3306
user-dev = root
password-dev = mapleace

mysqlsh = C:/Program Files/MySQL/MySQL Shell 1.0/bin/mysqlsh
```