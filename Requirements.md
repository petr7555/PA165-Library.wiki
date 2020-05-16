# General
* ~~in every class there will  be javadoc @author with the name of the class author~~
* ~~every team member should work with different entities on different parts of the project; one creates implementation, second one creates tests~~
* ~~use pull requests~~
* ~~must be able to be built using `mvn clean install`~~
* ~~each member of the team must implement (mostly independently) part of user interface, both controller and view~~
* ~~use logger extensively~~

# 1st milestone
* ~~create a Github project and repository~~ 
* ~~make it public for reading~~ 
* ~~choose a short and descriptive name~~
* ~~create project wiki~~
  * ~~project description~~
  * ~~use case diagram~~
  * ~~class diagram for entity classes and associations between entities~~
* ~~create 4 entity classes - Book, SingleLoan, Loan, User~~
* ~~create a DAO layer interface, e.i. repositories~~
* ~~create proper javadoc for DAO layer interface.~~
* ~~create the JPA implementation of the DAO classes (CRUD operations) - this is not required since I use "powerful" repository interfaces~~
* ~~create tests for DAO classes (use in-memory database) - H2 database, same as for production~~
* ~~correct implementation of equals and hash code~~

# 2nd milestone
* ~~add facade layer interfaces~~ 
  * ~~Everything that should happen in the system must be available through these interfaces (create entities, deleting them etc), e.i. contains business logic.~~
  * ~~at least 2 non-trivial business functions on service Layer - is "find single loans for book id" non-trivial?, there is non-trivial findAllBooks() in BookFacade which sets whether the book is available or not.~~
* ~~add facade layer implementations~~
* ~~all the classes must be wired via dependency injection; your service objects should obtain an instance of the EntityManager that way - in my case of Repository~~
* ~~facade interfaces reference DTOs~~
* ~~create DTOs~~
* ~~service interfaces reference entities - no need to add interface~~
* ~~use Dozer for mapping on facade layer~~
* ~~facade layer drives transactions - add @Transactional here~~
* ~~should have following modules:~~
  * ~~DAO layer - `library-persistence`~~
  * ~~service layer and facade layer implementation - `library-service`~~
  * ~~API layer - DTOs and facade interfaces - `library-api`~~
* ~~service layer will use DAO layer~~
* ~~facade layer will use service layer~~ - don't know what this means
* ~~DataAccessException is thrown in case of any exception on a the DAO layer - the ability to implement @ControllerAdvice  and @ExceptionHandler has been shown, while not throwing implementation-specific exception~~
* ~~one simple unit test per method on facade layer - happy scenario~~
* ~~extensive unit tests for the service layer (particularly for 2 non-trivial functions)~~
* ~~all tests of service layer must use mock Repository objects - @Mock and @InjectMocks~~
* ~~test endpoints and prevent infinite recursion~~

# 3rd milestone
* ~~be able to start web application from command line easily - run `mvn clean install` in project root folder~~
* ~~the web application must be available on http://localhost:8080/pa165~~
* ~~application should use in-memory database (data may be reset on restart)~~
* ~~React frontend~~
* ~~UI should allow to carry out all business functions of the system~~
* ~~fill in all the necessary data automatically - DataConfiguration class~~
* ~~use validations on user interface~~
* ~~FE uses REST layer~~
* ~~the web interface layer may reside in separate maven module - it is in `library-rest/src/main/react`~~
* ~~have a basic REST interface - only what is required for UI~~
* ~~must be accessible at http://localhost:8080/pa165/rest~~
* ~~does not need to be secured~~ - it is
* ~~include a README file with instructions on how to test the REST interface (e.g. CURL commands for command line)~~
* ~~2 roles in the system (differences in user interface or in capabilities) - USER, ADMIN)~~
* ~~login form (not HTTP Basic - Spring login form)~~
* ~~passwords should not be saved in the database in the open form~~

# Final requirements
* team leader will sign up for the defense in the IS for the time slot where his assigned seminar tutor will be present
* all team members must be present
* come 15 minutes in advance and make sure you set up all HW and SW to be ready to present your application on time
* fix all mistakes and bugs in your project (72 hours before start of your defense)
* be prepared to show some portions of your source code
* refine the GUI so that the presented application looks good
* casual dress code
* prepare slides and present your project to the committee
* prepare answers to possible questions that your seminar tutor *might* send you in advance (latest 24 hours before defense)
* time limit for the defense is 15 minutes (strict): presentation - 7 minutes, live demo - 2 minutes
* presentation should cover:
  * business logic (what is it for and what does it do)
  * technologies used
  * team cooperation (who did what)
  * your feedback (what you liked and what you didn't in PA165, any content you think PA165 should cover)
  * anything that you think should be considered worth bonus points, like some particular design, the way a feature was 
    implemented, usage of a specific framework, etc...

