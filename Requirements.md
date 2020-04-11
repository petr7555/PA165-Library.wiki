# General
* in every class there will  be javadoc @author with the name of the class author - (check at the end)
* every team member should work with different entities on different parts of the project; one creates implementation, second one creates tests
* use pull requests
* must be able to be built using `mvn clean install`

# 1st milestone
* create a Github project an repo
* make it public for reading
* choose a short and descriptive name
* create project wiki
  * project description
  * use case diagram
  * class diagram for entity classes and associations between entities
* create 4 entity classes - Book, SingleLoan, Loan, User
* create a DAO layer interface, e.i. repositories
* create proper javadoc for DAO layer interface.
* create the JPA implementation of the DAO classes (CRUD operations) - this is not required for us as we use powerful repository interfaces
* create tests for DAO classes (use in-memory database) - H2 database, same as for production
* correct implementation of equals and hash code

# 2nd milestone
* add facade layer interfaces 
  * Everything that should happen in the system must be available through these interfaces (create entities, deleting them etc), e.i. contains business logic.
  * at least 2 non-trivial business functions on service Layer
* add facade layer implementations
* all the classes must be wired via dependency injection; your service objects should obtain an instance of the EntityManager that way
* facade interfaces reference DTOs
* create DTOs
* service interfaces reference entities
* use Dozer for mapping on facade layer
* facade layer drives transactions - add @Transactional here
* should have following modules:
  * DAO layer - `library-persistence`
  * service layer and facade layer implementation - `library-service`¨
  * API layer - DTOs and facade interfaces - `library-api`
* service layer will use DAO layer
* facade layer will use service layer - don't know what this means
* DataAccessException is thrown in case of any exception on a the DAO layer
* one simple unit test per method on facade layer - happy scenario
* extensive unit tests for the service layer (particularly for 2 non-trivial functions)
* all tests of service layer must use mock DAO objects

