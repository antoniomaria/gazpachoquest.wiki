# Project Detailed layout

<code><pre>
└── gazpachoquest
    ├── api <== Apache CXF Rest WebProxy classes
    ├── components <== Goodies and helpers for Service Layer
    ├── dtos <== [Data Transfer Objects](http://java.dzone.com/articles/jpa-implementation-patterns-3)
    ├── eclipse <== Eclipse Clean up and code conventions
    ├── eer <== [Enhanced Entity relationship Diagrams](http://en.wikipedia.org/wiki/Enhanced_entity%E2%80%93relationship_model)
    ├── facades <== [Facade layer](http://java.dzone.com/articles/jpa-implementation-patterns-3)
    ├── jaas <== Custom JAAS login module
    ├── launcher <== Installer Application
    └──  persistence <== DAO Layer
        ├── dao <== Spring DATA Repository layer
        ├── db <== Data base settings
        ├── domain <== Domain Objects
        ├── jpa <== JPA helpers classes for DAO Layer
        └── qbe <== JPA Query By Example Implementation
    ├── questionnaires-ui <== Vaadin 7 Questionnaire - FrontEnd
    ├── questionnaires-backend 
    └── rest <== Restful interface
        ├── rest-cxf-contrib <== HMac filter for Apache CXF
        ├── rest-security <== Shiro JPA Realm
        └── rest-web <== Apache CXF Rest Application
    ├── services <== Services Layer
    ├── sketches <== Wireframes
    ├── testsuite <== Helper classes for DBUnit
    └── tools
        ├── codelab <== Test project to play around the existing classes experience
        ├── dbextractor <== Java Application which dumps data-base to DbUnit Format (XML)
        ├── dbpopulator <== Java Application which populate the database which sample data
        ├── ddlgenerator <== JPA to DDL application
        ├── exporter <== Java Application which exports existing questionnaire definition into XML format 
        └── importer <== Java Application uses to import questionnaire definitions in XML format
    └── types <== Enum classes use over all application

</pre></code>