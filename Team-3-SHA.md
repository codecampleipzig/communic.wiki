💬  **Slack Channel**: screaming-hairy-armadillos

## Daily
* [Daily 11.11.2019](#daily-11112019)

### Daily 11.11.2019
Message from Simona:
> We had the standup, and:
Nico and I will be working on testing and documentation for the Create Toolbar user story
Anahita will be researching on routing modules and navigation
We all should clone the communic repo on our machines and put the code we have so far there, then commit the changes BEFORE we do testing and documentation.
In order to do this, we took the liberty of modifying the user story cards in the SHA kanban board on github (added some tasks in the task list under the Toolbar story and I think there are several others that were created).
POs are adding the user stories we defined so far in there, but you already know that.

### ~~Note for Toolbar - TODO:~~
~~Need confirmation whether to enter two new user stories for the toolbar:~~
* [ ] ~~UI - Responsive toolbar OR Responsive Home page~~
* [ ] ~~UI - Toolbar > UserThumbnail to have round shape~~

### Epic for search - for future implementation:
* (Suggestion) Fuzzy search - check out the following resources for implementation:
https://www.postgresql.org/docs/9.1/fuzzystrmatch.html
* Search for Projects in Project Description and Goal
* Search for Users 
* Search for Tasks
* Once we have project tags --> implement searching by tags
* (Suggestion) Handling language-specific characters (umlauts, accents, etc):
   * If user enters "Cöde" as search term, search results can contain matching records with "Code" as search term
   * If user enters "Code" as search term, search results can contain matching records with "Cöde" as search term