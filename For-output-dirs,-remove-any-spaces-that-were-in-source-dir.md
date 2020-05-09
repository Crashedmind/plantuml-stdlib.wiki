
# Input: Example Source icons (GCP) 
````
ls -1 ../source/official/
'AI and Machine Learning'
'API Management'
Compute
'Data Analytics'
Databases
'Developer Tools'
'Hybrid and Multi Cloud'
'Internet of Things'
'Management Tools'
Migration
Networking
Security
Storage
````

# Output: 
````
ls -1 ../dist/
AI_and_Machine_Learning
API_Management
Compute
Data_Analytics
Databases
Developer_Tools
Hybrid_and_Multi_Cloud
Internet_of_Things
Management_Tools
Migration
Networking
Security
Storage
````

# Design

A bash script is used.

Decided to pre-process files before icon-builder.py is run. 
* This keeps the icon-builder.py simpler
* This allows it to be setup as a separate workflow action

***
### Project Board Card
https://github.com/Crashedmind/plantuml-stdlib/projects/1#card-37879867

***
### Github Source 

No longer applicable: this was doing it in the icon-builder.py 
https://github.com/Crashedmind/aws-icons-for-plantuml/commit/eabeab91005a1a6c9b9aea265e7735776986acc7#diff-d6c5855a62cf32a4dadbc2831f0f295f