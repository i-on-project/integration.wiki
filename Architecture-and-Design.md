i-on is a long-lived and iteratively built initiative and the Integration project is no exception. Regular updates are expected to add support for new programmes and institutions as the initiative grows, and maintenance will be necessary to keep producing robust and valid data each semester, as source data changes.

![](https://github.com/i-on-project/integration/blob/master/img/ion_integration_architecture.png)

## i-on Integration Architecture
The i-on Integration architecture has three major components: the application, the database, and the file repository.

The application, containing business logic and handling all processing tasks. A Postgres database that contains the Spring Batch Metadata that holds the information related to batch job instances, batch job execution, and step execution. Finally, the file repository server, where output files resulting from job execution are stored, is implemented as a Git repository hosted on a Git server.

## i-on Integration project structure
Our approach was to implement a project structure reflecting a simpler Domain-Driven Layered Architecture (as proposed by Eric Evans in this _Domain Driven Design_ book) that will help clearly define application boundaries, allow more cohesive design aspects, and make these designs easier to interpret and modify.

As described in the figure below the architecture is divided in four layers that provide separation of concerns, splitting concepts integral to i-on Integration. 

Each layer only interacts with layers below it in the architecture diagram.

![](https://github.com/i-on-project/integration/blob/master/img/ion_Layered%20Architecture.png)