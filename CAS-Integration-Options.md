## [CAS](http://jasig.github.io/cas/4.0.x/index.html) Integration

This page details several possible methods of integrating mapfish-print with [CAS](http://jasig.github.io/cas/4.0.x/index.html).  This page contains concepts 
and brainstorming and thus some suggestions may not be useful in practice or in particular infrastructures.  Please read the page and using the provided 
information decide what is the most useful solution for your particular case.

There are two integration levels to consider when integrating with [CAS](http://jasig.github.io/cas/4.0.x/index.html):

* Configure Mapfish Print to authenticate the current user with [CAS](http://jasig.github.io/cas/4.0.x/index.html) and use that authentication and authorization
 to control access to the various protected resources within Mapfish Print.
* Configure Mapfish Print to authenticate the current user with [CAS](http://jasig.github.io/cas/4.0.x/index.html) and _use that authentication to access protected Geoserver Resources_

### Access Protected Mapfish Print Resources

In Mapfish Print certain resources (templates, configurations) can be secured so that only users with particular authorization (based on Roles) will
be permitted to access the resources.  The reason that one might decide to secure particular templates/configurations is because it is possible to 
configure templates to directly connect to databases or other servers.  In these cases authentication information might be included in the templates and
thus the resulting reports could include sensitive/private information.   

The default configuration uses basic authentication to authenticate users.  The users are explicitely declared in the
spring application context.  However the full power of [Spring Security](http://projects.spring.io/spring-security/) is available to those who wish to deploy 
Mapfish Print and secure particular resources. 

CAS is one of the [Spring Security](http://projects.spring.io/spring-security/) options available.  See http://docs.spring.io/spring-security/site/docs/4.0.1.RELEASE/reference/htmlsingle/#cas 
for details on configuring Mapfish Print to work with CAS.

### Forward Authorization to Geoserver

At the time of this writing development work needs to be done to get MFP to authenticate with CAS and then send the authentication information to the Geoserver.  See https://github.com/mapfish/mapfish-print/issues/255 
for the status of the changes that are required for this topic.

#### Forward Authentication Headers

#### CAS Proxy Tickets

#### Super User

#### Privileged User Mapping