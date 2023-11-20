Welcome to my Spring-Boot journal!

# 2:5) CRUD Operations
Here we created all of our operations for our content calendar. We are not using a service package like we did in our Introduction API and our controller is talking directly to the repository. From what I know, I do not see this causing any problems as this seems to be able to function just as well. Quickly creating these CRUD operations in this lesson made me feel more comfortable with coding using Spring and I am learning a lot. 

# 2:4) Spring MVC
A record is a class which serves only to store immutable data. They can make storing data much easier and less complex. In our content calendar, we created a record for our content, which takes several parameters describing each piece of content. An enum contains a set of predefined, related values. For example, in our content calendar we created an enum to represent the progress status of our content, containing the values IDEA, IN_PROGRESS, COMPLETED, and PUBLISHED. 

# 2.3) Application Context
Link to documentation: https://docs.spring.io/spring-framework/reference/.
This lesson gave me a much better understanding of what exactly Spring is and how these annotations work. 

# 2.2) Spring Initializer
The basic package hierarchy for the content-calendar is everything being kept under the src → main → Java → edu.depaul.contentcalendar package. In this package we can organize our sub-packages, including the controller, service, and model. This is important because everything should be kept under the main package for Spring to work correctly and we need to organize our packages so we can easily work with them. 

# 2.1) Spring Boot Deep Dive
We are using the Spring framework, which is massive and can be used to build web applications and microservices. Spring Boot allows us to simplify our Spring development. It does this in three main ways: Spring Boot starters, which are bundles of dependencies designed for a certain purpose, already in the correct versions and working correctly together; Auto configuration, which automatically provides datasource configuration, using sensible default settings and specific settings for different defined purposes. The configuration is also customizable, but having most of the work done for us is very helpful; and Production ready, which starts with the actuator that provides features including endpoints that can give us insight into our application, observability (logging, metrics, and distributed tracing) which is automatically set up for us, and the ability to build something for production in a lot of different ways for wherever we’d like to host our application. In this unit, we’re going to build a web application that interacts with a rest API, which interacts with in-memory collection (and later will interact with a database) and returns JSON responses. We are going to be building a content calendar. By the end of this unit, I will have learned how to build simple applications using Spring Boot. 