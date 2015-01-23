# Application diagrams #

## Overview Domain layer Class diagram ##

![Overview Domain class diagram](http://antoniomaria.github.io/public/img/OverviewDomainClassDiagram.png)

## Overview DTO layer Class diagram ##

![Overview DTO class diagram](http://antoniomaria.github.io/public/img/OverviewDTOClassDiagram.png)

## Oversimplified Role based access control Class diagram ##

![Overview Role based access control Class diagram](http://antoniomaria.github.io/public/img/RBACSimplifiedClassDiagram.png)
 * Users have many roles
 * Roles have many users
 * Atomic Permissions are given to Users and Roles
 * Permissions grant privileges over Securizable objects.
 * Permissions are generics (Read, Update, Remove, Creation..) and they are identified with a int mask.
 * Those entities which need to be secured are called Securizable, and they implement Securizable interface.
 * Every Securizable entity should provide a permission class (ResearchPermission in the example) which links role or user with the secure entity (Research)