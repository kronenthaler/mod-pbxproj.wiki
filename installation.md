# Installation

## Using pip
You can install this project directly without cloning it by executing:

```
sudo pip install pbxproj
```

## Using setup.py
You need to clone this repository, open a terminal and go to the folder and execute:

```
git clone https://github.com/kronenthaler/pbxproj.git
sudo python setup.py install
```

## What's installed

The _pbxproj_ module has 2 dependencies installed, [openstep_parser](https://github.com/kronenthaler/openstep-parser) and [docopt](https://github.com/docopt/docopt)

Additionally, 4 commands are installed on the system: `pbxproj`, `pbxproj-file`, `pbxproj-flag`, `pbxproj-folder`.
These commands allow you to use the python module as a CLI for the most commonly used tasks: add/remove files/flags/folders. Still, if your needs are more sophisticated, you can always write your own python script and use _pbxproj_ module to achieve your goal.

## Licensing

This module is licensed under MIT license.