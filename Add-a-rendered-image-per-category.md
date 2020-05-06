# Description

In addition to the symbols.md, create a puml file per category in dist/ e.g. dist/AWSCostManagement.puml that lists all the icons for that category in macro form e.g. Budgets(Budgets, "Label", "Technology",). 

This would then be converted to png. This is useful to see the rendered puml icons/files with colors (currently the symbols.md shows the original png - where the version rendered from puml may not look as good). 

Or as an alternative, use the png rendered from the puml in the symbols.md (instead of the original png)

First mentionedin https://github.com/awslabs/aws-icons-for-plantuml/pull/21#issuecomment-623695145


# Proof Of Concept
A quickNdirty PoC has been done by editing the icon-build.py. 
To show the icon with coloring - but without label and technology - this functionality was also PoC'd: 

This depends on https://github.com/Crashedmind/plantuml-stdlib/wiki/Add-Bare-icon-Macro-support

# Acceptance Criteria
- [ ] As a user, I want to see what the created puml files will look like, before I use them or so I can consider changing them.


***
### Project Board Card
https://github.com/Crashedmind/plantuml-stdlib/projects/1#card-37695112