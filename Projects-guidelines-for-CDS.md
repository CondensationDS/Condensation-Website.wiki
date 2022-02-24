# Links to CDS projects
* [GitHub Project](https://github.com/orgs/CondensationDS/projects/1) -->  will be deprecated
* [CDS-Website project](https://github.com/orgs/CondensationDS/projects/2/views/1)

# Dev team
The dev team follows Scrum’s main work principles:
- **Transparency:** the work and the progress of the team must be clear and understood by the team members.
- **Inspection:** the team inspects the work and the process regularly in order to adjust it if necessary.
- **Adapation:** the team makes changes in the process if necessary in order to improve the team’s work. 

The team is composed of developers and a PO (project owner). The developers are achieving the work. The PO is responsible for organizing and keeping up to date the backlog (see explanation below).

## The backlog
The dev team bases their work on a shared "todo list" called the backlog:
- All the work that needs to be done is described in the backlog.
- The work is cut down into pieces called stories. A story describes clearly a set of related tasks that need to be done together.
- The backlog is constantly evolving: items in the backlog are added, removed, refined or done.
- Anybody in the team can add or refine work in the backlog. But only one person is responsible for its final organization (usually the PO).

## The stories
The dev team defines and describes the tasks within stories: 
- The stories are shared between the members of the dev team. 
- One person is assigned to a story but the whole team is accountable for all the stories. 
- The stories are written following a guideline in order to make them as clear and transparent as possible. 
- The guideline can be adapted if necessary.

## The board
The board helps the dev team to visualize the progress of the work. It is made of 5 columns:
- A backlog column gathering all waiting items 
- A ToDo column gathering the stories in the current sprint (work time period --> to be defined)
- A In process column gathering stories that are currently worked on
- A Done column gathering the stories that are finished
- An Abandoned column gathering the stories that are cancelled.
- Stories for a current sprint are dragged in the todo column at the beginning of a sprint (work time period --> to be defined). 
- Stories can be abandoned if they become obsolete.
- A story is done if it respects the definition of done. 

## Definition of done
The dev team defines a definition of done in order to make sure that the work done is meeting the expectations. 
A story is done, if and only if : 
- All the acceptance criteria are respected
- All the tasks are done 

## Git process
### Git flow
- For each story for which we need to change the code a branch needs to be created. Here is the syntaxe for the branch name : 
  - For features : feature/TicketID_a_name_that_describes_the_story_purpose
  - For bugs : bugFix/TicketID_a_name_that_describes_the_story_purpose
- The development is done on this new branch. It is important to limit the number of commits in order to keep a clean git tree. Only things that are working are commited.
### Creating a pull request
When the development is done on a branch, a pull request is created as follow :
- A description explains any point that can be difficult to understand for the reviewers 
- 1 reviewer is assigned for small stories, 2 can be assigned for bigger ones
- The pull request is linked to the story
- The last person to approve the PR also merges into the main branch
- The branch can be deleted after merging

### What to do in case of conflict
- Github allows to fix the conflict directly in the platform, and commit there.
- Another solution is to merge the main branch into the current branch (and not the opposite). Then, the conflict can be resolved on the current branch. Finally the code can be commited and pushed again. 
## Style guide lines 
### Writing stories
### Writing code
# External contributors 
## Reporting bug
## Making pull requests
