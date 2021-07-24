The user interface layer is responsible for handling all user interaction, even if the user is another machine, via a simple web API. Due to its place on top of the architectural diagram, no other layer has knowledge or can interact with the UI layer, thus making it easily replaceable in the future, should the need arise, without affecting the rest of the system (Martin, 2012).

Job management is the sole purpose of the UI Layer, and it is achieved by exposing a small set of resources that allows users to create new Job executions, query currently running or pending jobs and obtain details about a specific job execution. 

|Resource	|HTTP Method	|Purpose|
|-|-|-|
|/jobs	|GET	|Retrieve all running jobs|
|/jobs/{id}	|GET	|Retrieve details about a specific job|
|/jobs	|POST	|Create a new job execution|
|/swagger	|GET	|Swagger UI based on Open API Specification |

The full API specification is available in OpenAPI  format through the /swagger resource.
Every request that triggers a job execution will launch it asynchronously and immediately return a job ID that can be used to track its status and execution parameters.

Due to the Integration project already being built using the Spring framework it made sense to use another Spring module to implement the Web API. Specifically, the Spring Boot Starter Web module.
The package consists of a main module, the Job Controller that implements the API endpoints described earlier, and two supporting modules: 
* Input: contains the `InputProcessor` and DTOs to hold incoming request data. 
* Output: holds outbound DTOs and logic to convert Job information received from the application core into their output representations.
Each valid web request will result in a call to the Application Layer’s Job Engine.

### Input Processor
The `InputProcessor`, used to handle incoming job creation requests, exposes a single method through its interface: `getJobRequest(CreateJobDto)`: `AbstractJobRequest`, which receives a DTO containing the body of the incoming web request, validates its contents and returns a `JobRequest` object which can then be safely submitted to the Job Engine.
This validation checks whether all mandatory parameters have been filled (not null or blank) and if the requested Job Type is valid. The Job Type, as defined in the Application Layer, can be for one of the three presently supported information document types: timetables, evaluation schedules and academic calendars. 

