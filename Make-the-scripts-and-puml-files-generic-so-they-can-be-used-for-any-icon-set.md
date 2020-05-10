# Description
The repo and scripts will be used for generating other icon sets (not just AWS).

## Generated puml files
- [x] Remove Copyright
- [x] Allow user to specify what to replace AWS with e.g. AWSEntityColoring -> OSAEntityColoring 
- [x] Move the existing various config options from script to the config.py file

### Allow user to specify what to replace AWS with e.g. AWSEntityColoring -> OSAEntityColoring 
use an environment var in script called PREFIX - it will default to ""
config.yml is more about the icon config.

### puml header files
Manually Rename puml header to remove AWS e.g.
AWSC4Integration.puml -> C4Integration.puml
AWSCommon.puml -> Common.puml

PREFIX = "AWS"
Do the conversion here copy_puml ()
"Copied file ../source/Bare.puml to ../dist/AWSBare.puml"
***
### Project Board Card
https://github.com/Crashedmind/plantuml-stdlib/projects/1#card-37695061