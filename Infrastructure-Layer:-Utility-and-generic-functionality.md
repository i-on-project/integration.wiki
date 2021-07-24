The infrastructure layer provides generic technical capabilities that could, in theory, be reused in any other project.
This layer includes functionality such as downloading a remote file, interacting with a git server, connecting to a database, or emitting notifications.
## Scheduler
I-on Integration no longer schedules its own job executions and exposes a public API to this effect, delegating scheduling tasks to outside actors.
This design allows other i-on projects to request job executions on demand, as they might have their own internal logic to detect or predict source data changes (or simply require data in a format that is not yet available). However, this is not sufficient to guarantee data will be updated regularly and predictably.
To keep data updated on a regular and predictable basis we have introduced the Scheduler component. The Scheduler’s main and only responsibility is to periodically call Integration’s web API to trigger job executions.

## File Repository
Part of the decoupling between the Integration and Core projects was the deprecation of the Write API which led to the need to create the shared File Repository.
This repository is designed to act as an intermediate data holder that can be read and written to programmatically by all i-on projects. 
Several alternate services fit this purpose such as Microsoft SharePoint  or Google Drive , but the choice was made to use a git  repository hosted on GitHub as it meets our requirements: can be used as a file repository, allows public access, and provides versioning. Additionally, GitHub allows the creation of Pull Requests, to be used as a manual quality control mechanism to ensure files are reviewed by a human before being made available to the public at large.
Output files are exported to the [integration-data GitHub repository](https://github.com/i-on-project/integration-data). More information about the file structure can be found in the readme section of that project.