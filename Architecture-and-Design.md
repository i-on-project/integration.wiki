i-on is a long-lived and iteratively built initiative and the Integration project is no exception. Regular updates are expected to add support for new programmes and institutions as the initiative grows, and maintenance will be necessary to keep producing robust and valid data each semester, as source data changes.

### i-on Integration Architecture
The i-on Integration architecture has three major components: the application, the database, and the file repository.
The application, containing business logic and handling all processing tasks.
A Postgres database that contains the Spring Batch Metadata that holds the information related to batch job instances, batch job execution, and step execution. Postgres was already in use on Integration ’20, a decision that we found no reason to change since it is free, open source, and was frequently used throughout our courses at ISEL.
Finally, the file repository server, where output files resulting from job execution are stored, is implemented as a Git repository hosted on a Git server.

### i-on Integration project structure
The original project architecture relied on creating package structures based on generic functionality (i.e., builder, config, factory, file, etc.). Moreover, within each of these packages, three additional packages were often created: interfaces, implementations, exceptions.
This approach, while practical in the short term, blurs the line between business logic and infrastructure.
Our approach was to shift project structure into a simpler Domain-Driven Layered Architecture that will help clearly define application boundaries, allow more cohesive design aspects, and make these designs easier to interpret and modify.
As described in the figure below the architecture is divided in four layers that provide separation of concerns , splitting concepts integral to i-on Integration. Each layer only interacts with layers below it in the architecture diagram.

 
### Domain-Driven Layered Architecture

These four layers will be used throughout the document to describe functionalities and their respective implementation.
