The infrastructure layer provides generic technical capabilities that could, in theory, be reused in any other project.
This layer includes functionality such as downloading a remote file, interacting with a git server, connecting to a database, or emitting notifications.

## Git Handler
Submitting data to a git repository is one of the main new features of Integration ‘21 due to the decision to submit all output to a common repository on GitHub. To interact with Git, we have opted to use the [JGit library](https://www.eclipse.org/jgit/). JGit exposes two API levels: plumbing and porcelain. Plumbing APIs are for interaction with low-level objects while the porcelain APIs allow for more user-friendly and high-level interactions.
To encapsulate dependencies and implementation details we created two interfaces:
* `IGitHandlerFactory` is a functional interface whose single method, checkout, returns an `IGitHandler` object. Checkout expects authentication information to connect to a remote repository, as well as the path to a local directory on which to place retrieved data.
* The `IGitHandler` interface is an abstraction for interactions with a single Git repository that exposes a subset of Git commands such as `add`, `commit`, and `push`.
`IGitHandler` defines an update method that updates the repository by running `git fetch` and `git pull`, verifies if the target branch exists in the remote server and, if it does not, will create and publish the branch.

## File Hash
File hashes are used by file parsers on the _Domain Layer_ to skip processing files that have already been parsed. This service is provided by the `IFileDigest` functional interface that expects a `File` argument and returns a `ByteArray` containing its calculated hash value. Its implementation, `FileDigestImpl`, calculates the file’s hash value using a Message Digest with the SHA-256 algorithm.
The `IHashRepository` interface allows clients to search for previously calculated hashes, as well as inserting or updating hash values in the database.

## Integration Job Repository
Spring Batch maintains its own database schema to persist and retrieve data necessary to regular operation. To avoid creating additional database tables we have opted to create a database View that queries [Spring Batch’s default schema](https://docs.spring.io/spring-batch/docs/current/reference/html/schema-appendix.html#metaDataSchema) and provides a unified view of job metadata. 

This query, if unchanged, produces multiple rows per job execution due to the `JOIN` with the `batch_job_execution_params` table as it contains one row for each job parameter, and these have a 1-to-many relationship with the `batch_job_execution` table. To avoid creating repeated tuples we use the `crosstab` function to pivot job parameters into table headers, thus allowing the query to return only one row per job execution.