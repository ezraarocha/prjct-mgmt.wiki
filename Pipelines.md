# How to use pipelines with [ZenHub](https://www.zenhub.com/)
## The pipelines that are used in the Goin' Project allow developers, testers, and reviewers to easily manage tasks through their lifecycle without getting lost or forgotten. The task lifecycle will progress through seven pipelines: _New Issues_, _Icebox_, _Backlog_, _Backlog Sprint_, _In Progress_, _Review_, and _Closed_. There will _never_ be more than 7 pipelines in a repo. Instead labels will be used to filters these pipelines to a more granular level.

![](http://www.post-gazette.com/image/2015/01/02/ca11,99,4000,2758/489194691.jpg)

-

### New Issues
* Any new issue goes here by default and _must_ be labeled and moved to the Backlog as soon as possible. Issues in New Issues have _no milestone_.

### Icebox
* Tasks placed _on hold_ to come back to at a later time. Issues in the Icebox have _no milestone_.

### Backlog
* Tasks are placed here after they have been _labeled and validated/prioritized_. In order for these issues to be moved to the next pipeline, Backlog Sprint, they need a milestone.

### Backlog Sprint
* Tasks are placed here when they _receive a milestone & estimate_ and are waiting to be _assigned_ to a team member. In order to move these issues to In Progress, the assignee must NOT have any other assignments In Progress.

### In Progress
* These tasks are assigned to a teammate and are currently being worked on. _Only one task per teammate_ is allowed in this pipeline at a time. If the task is not being worked on it needs to be placed in Backlog Sprint. If the task is ready for review it needs to be moved to the next pipelines, which is Review.

### Review
* Tasks in this pipeline are either _waiting_ for code to be reviewed, quality assurance review locally, on Dev, or on Staging. If the tasks function as expected they can then be closed, if not then they either get labeled for Code Review within the Review pipeline, sent back to In Progress to be fixed right away, Backlog Sprint to be fixed within the milestone deadline, or Icebox if they are put on hold for a later date outside of the milestone.

### Closed
* These tasks have _passed_ quality assurance tests and behave as expected.