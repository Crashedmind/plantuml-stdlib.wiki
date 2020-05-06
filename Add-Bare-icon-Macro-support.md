# Description


# Proof Of Concept

Bare.puml - a simpler version than AWSSimplified.puml

`
!definelong AWSEntity(e_sprite, e_color)
rectangle "<color:e_color><$e_sprite></color>" 
!enddefinelong
`


Batch.puml

`
!define Batch(e_alias) AWSEntity(Batch, #D86613) as e_alias
`

User puml file

`
!#include Batch.puml 
!#include Bare.puml 

Batch(whatever)
`



# Acceptance Criteria
- [ ] As a user, I want to have the option to add an icon with the bare minimum effort and info (no label or technology but with color).
- [ ] As a user, I want the icon to appear if I call the same macro more than once.




***
### Project Board Card
https://github.com/Crashedmind/plantuml-stdlib/projects/1#card-37714596
