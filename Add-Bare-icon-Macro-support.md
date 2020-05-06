# Description


# Proof Of Concept
`
!definelong AWSEntity(e_sprite, e_color)
rectangle "<color:e_color><$e_sprite></color>" 
!enddefinelong
`

`
' Batch.puml
!define Batch(e_alias) AWSEntity(Batch, #D86613) as e_alias
`

`
!#include Batch.puml 
!#include Bare.puml 

Batch(whatever)
`



# Acceptance Criteria
- [ ] As a user, I can easily scale an icon by making changes to my puml file icon Macro call only, so I can show the same icon in different sizes




***
### Project Board Card
