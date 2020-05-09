
# Description
PlantUML supports scaling of icons. 
However, current AWSEntity macros don't support this.

See section "Add Scaling to AWSEntity Macro" in https://www.mytechiebits.com/PlantUMLSpriteLibraries

# Example User file

"Modes - Technical Scale View.puml"
````
Users(sources, "Events", "millions of users", "description", 0.8)
APIGateway(votingAPI, "Voting API", "user votes", "", 2)
Cognito(userAuth, "User Authentication", "jwt to submit votes", "", 1.2)
````
"Modes - Technical View.puml" equivalent below to highlight differences

````
Users(sources, "Events", "millions of users")
APIGateway(votingAPI, "Voting API", "user votes")
Cognito(userAuth, "User Authentication", "jwt to submit votes")
````
# Decisions
**less is more**
1. Do NOT do scaling for sequence diagrams - it makes less sense.
2. Add 1 macro only for scaling - rather than adding N more i.e. add a scale parameter for each existing macro - currently 3 (where N is the number of existing macros). So added scaling to the macro with most parameters i.e. the one that offers most user specification. Description parameter can be blank via "" by user per example above.

# Proof Of Concept
Done per https://www.mytechiebits.com/PlantUMLSpriteLibraries

# Acceptance Criteria
- [-] As a user, I can easily scale an icon by making changes to my puml file icon Macro call only, so I can show the same icon in different sizes
- [-] As a user, I have a reference for how to do this - examples, documentation etc...
- [-] As a user, I can scale any icon in stdlib in the same way



***
### Project Board Card
https://github.com/Crashedmind/plantuml-stdlib/projects/1#card-37688931
