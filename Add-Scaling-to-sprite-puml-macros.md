
# Description
PlantUML supports scaling of icons. 
However, current AWSEntity macros don't support this.

See section "Add Scaling to AWSEntity Macro" in https://www.mytechiebits.com/PlantUMLSpriteLibraries

# Example
Given https://github.com/awslabs/aws-icons-for-plantuml/blob/master/dist/Compute/Batch.puml 

Add a scale parameter to each macro (but not replace existing macros i.e. for each existing macro, add a duplicate that also supports scale):

!define Batch(e_alias, e_label, e_techn, **scale**) AWSEntity(e_alias, e_label, e_techn, #D86613, Batch, Batch, **scale**)

!define Batch(e_alias, e_label, e_techn, e_descr, **scale**) AWSEntity(e_alias, e_label, e_techn, e_descr, #D86613, Batch, Batch, **scale**)

!define BatchParticipant(p_alias, p_label, p_techn, **scale**) AWSParticipant(p_alias, p_label, p_techn, #D86613, Batch, Batch, **scale**)

!define BatchParticipant(p_alias, p_label, p_techn, p_descr, **scale**) AWSParticipant(p_alias, p_label, p_techn, p_descr, #D86613, Batch, Batch, **scale**)

## A simplified example: 
Batch(whatever,2) 
would resolve to 

!define Batch(e_alias, scale) AWSEntity(Batch*scale, #D86613) as e_alias

# Proof Of Concept
Done per https://www.mytechiebits.com/PlantUMLSpriteLibraries

# Acceptance Criteria
- [ ] As a user, I can easily scale an icon by making changes to my puml file icon Macro call only, so I can show the same icon in different sizes
- [ ] As a user, I have a reference for how to do this - examples, documentation etc...
- [ ] As a user, I can scale any icon in stdlib in the same way



***
### Project Board Card
https://github.com/Crashedmind/plantuml-stdlib/projects/1#card-37688931
