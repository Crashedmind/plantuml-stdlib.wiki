# Description


# Proof Of Concept

AWSBare.puml - a simpler version than AWSSimplified.puml - icon only with no text



# Acceptance Criteria
- [x] As a user, I want to have the option to add an icon with the bare minimum effort and info (no label or technology but with color).
- [x] As a user, I want the icon to appear if I call the same macro more than once.
- [x] As a plantuml stdlib developer, I want to render all icons with the icon image only for e.g. showing a diagram of what the icons look like.


# Decisions
Broadly there are 2 options - went with option 1.

## Option 1: Remove label and technology
1. No change to existing stdlib icon files.
2. Add a header AWSBare.puml only; when it is added to the user puml diagram it removes the label and technology

This is basically similar to AWSSimplified.puml but the label and technology are not added in macro i.e. 

AWSBare Macros looks like
````
!definelong AWSEntity(e_alias, e_label, e_techn, e_color, e_sprite, e_stereo)
rectangle "<color:e_color><$e_sprite></color>" <<e_stereo>> as e_alias
!enddefinelong

!definelong AWSEntity(e_alias, e_label, e_techn, e_descr, e_color, e_sprite, e_stereo)
rectangle "<color:e_color><$e_sprite></color>e_descr" <<e_stereo>> as e_alias
!enddefinelong
````

AWSSimplified.puml Macros for comparison
````
!definelong AWSEntity(e_alias, e_label, e_techn, e_color, e_sprite, e_stereo)
rectangle "<color:e_color><$e_sprite></color>\n\n==e_label" <<e_stereo>> as e_alias
!enddefinelong

!definelong AWSEntity(e_alias, e_label, e_techn, e_descr, e_color, e_sprite, e_stereo)
rectangle "<color:e_color><$e_sprite></color>\n\n==e_label" <<e_stereo>> as e_alias
!enddefinelong
````

## Option 2: Don't put label and technology in the user puml file in the first place
Bare.puml - a simpler version than AWSSimplified.puml
````
!definelong AWSEntity(e_sprite, e_color) rectangle "<color:e_color><$e_sprite></color>" !enddefinelong
````

Batch.puml
````
!define Batch(e_alias) AWSEntity(Batch, #D86613) as e_alias
````

User puml file

```` 
!#include Batch.puml 
!#include Bare.puml

Batch(whatever) 
````

***
### Project Board Card
https://github.com/Crashedmind/plantuml-stdlib/projects/1#card-37714596
