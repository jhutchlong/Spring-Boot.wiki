Listing and explaining the annotations I use in this unit.

# @SpringBootApplication
Our main Application class is annotated with the @SpringBootApplicaton annotation, which configures and sets up many things for us, basically setting up the entire Spring framework. 

# @Component
Tells Spring to set up configuration for and create a bean for this specific class.

# @Repository
A specialized version of the component annotation, which tells Spring that this class is a repository responsible for managing database operations and allows it to set up specific needed configuration.

# @RestController
A combination of the @Controller annotation (which tells Spring that the class is a controller and allows it to set up the specific configuration for that to function) and the @ResponseBody annotation (which automatically serializes what is returned into the HTTP response) which allows us to more easily set up our controller.

# @RequestMapping
Allows us to map specific web requests to our Spring Controller methods.

# @GetMapping
Tells Spring that our class is handling get requests and removes the need to set up an HTTP response.
