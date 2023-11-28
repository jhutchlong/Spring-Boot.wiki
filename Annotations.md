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
Tells Spring that we are handling GET requests and removes the need to set up an HTTP response.

# @PathVariable
An extremely useful annotation which allows us to extract part of the URI and use it as a method parameter.

# @PostMapping
Tells spring that we are handling POST requests and sets up handler methods which allow us to properly receive and process data.

# @RequestBody
Maps our HttpRequest body to a transfer or domain object, which allows automatic deserialization of the request onto a Java object. This is essential for our basic Spring API.

# @PutMapping
Tells Spring that we are handling a PUT request and to map PUT requests to our method. We have been using this for our update methods. 

# @DeleteMapping
Tells Spring that we are handling DELETE requests and maps these requests to our method.
