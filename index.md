# Index

## Installation
### Using pip
You can install this project directly without cloning it by executing:

```
sudo pip install pbxproj
```

### Using setup.py
You need to clone this repository, open a terminal and go to the folder and execute:

```
sudo python setup.py install
```

## Using as CLI
This repository allows you to use the project as a CLI tool or as python module inside your script.
If you clone the repository you can execute the CLI, you need to navigate to the repository folder first. Once there, you can execute the CLI version with:

```
python -m pbxproj <args>
```

_Note: If you installed it using pip, you can use the command above from any directory._

### CLI options
Currently the CLI only allows to add and remove flags on the project. It's a handy way to modify compilation or linking flags without the need of writing a full python script.

```
usage: Modify an XCode project file using a single command at a time.
       [-h] [-t TARGET] [-c {Debug,Release}] [-af AF] [-rf RF] [-b] project

positional arguments:
  project               Project path

optional arguments:
  -h, --help            show this help message and exit
  -t TARGET, --target TARGET
                        Target to modify
  -c {Debug,Release}, --configuration {Debug,Release}
                        Configuration to modify
  -af AF                Add a flag value, in the format key=value
  -rf RF                Remove a flag value, in the format key=value
  -b, --backup          Create a temporary backup before modify
```

For instance, it you want to add the `-ObjC` flag to a project, remove `-all_load` from the same project, on all configurations, on all targets, making a backup for security, execute:

```
python -m pbxproj -b -af OTHER_LDFLAGS=-ObjC -rf OTHER_LDFLAGS=-all_load MyApp.xcodeproj/project.pbxproj 
```


