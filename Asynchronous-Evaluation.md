### Motivation


### Design

* Formula evaluation on update is divided into 4 tasks: masking affected area, scheduling calculation tasks, performing calculation and pushing updated value.
* Only masking is performed within servlet thread and blocking user access. Instances of tasks can be performed concurrently at background.
* Constant blocking time on any update.