## [CAS](http://jasig.github.io/cas/4.0.x/index.html) Integration

This page details several possible methods of integrating mapfish-print with [CAS](http://jasig.github.io/cas/4.0.x/index.html).  This page contains concepts 
and brainstorming and thus some suggestions may not be useful in practice or in particular infrastructures.  Please read the page and using the provided 
information decide what is the most useful solution for your particular case.

There are two integration levels to consider when integrating with [CAS](http://jasig.github.io/cas/4.0.x/index.html):

* Configure Mapfish Print to authenticate the current user with CAS and use that authentication and authorization to control access to the various 
protected resources within Mapfish Print.
* Configure Mapfish Print to authenticate the current user with CAS and _use that authentication to access protected Geoserver Resources_

### Access Protecte Mapfish Print Resources

### Forward Authorization to Geoserver

#### Forward Authentication Headers

#### CAS Proxy Tickets

#### Super User