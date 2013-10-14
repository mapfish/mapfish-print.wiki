Mapfish print is an application that has servlet and command line wrappers.

## Proposal 1:
I propose splitting the application in mapfish-print-core, and then sub-projects, mapfish-print-web, and mapfish-print-cli which inherit/wrap the core capabilities.

This will allow better organization and navigation of the code and project.  This will also support allowing continued advances while keeping the code in sync with other upstream projects.

## Proposal 2:
I propose fully integrating the application into the spring framework.  This would provide many benefits.
First, the codebase is already using many of the spring conventions, just not getting the advantage of them being available from a framework (auto-wiring of beans, property injection, etc).

Second, by spring enabling the code, a world of plugins and extensions become available (none more important than security modules available out of the box).

Spring-web info can be found: http://docs.spring.io/spring/docs/3.2.x/spring-framework-reference/html/mvc.html
Spring-cli info can be found at: http://docs.spring.io/spring-shell/docs/current/reference/html/dev-shell.html