# Project Detailed layout

<code><pre>
└── gazpachoquest
    ├── api <== Apache CXF Rest Client
    ├── components
    ├── dtos <== [Data Transfer Objects](http://java.dzone.com/articles/jpa-implementation-patterns-3)
    ├── eclipse <== Eclipse Clean up and code conventions
    ├── eer <== [Enhanced Entity relationship Diagrams](http://en.wikipedia.org/wiki/Enhanced_entity%E2%80%93relationship_model)
    ├── facades <== [Facade layer](http://java.dzone.com/articles/jpa-implementation-patterns-3)
    ├── jaas <== Custom JAAS login module
    ├── launcher
    └──  persistence <== DAO Layer
        ├── dao <== Spring DATA Repository layer
        ├── db <== Data base settings
        ├── domain <== Domain Objects
        ├── jpa
        └── qbe
    ├── questionnaires-ui
    ├── questionnaires-backend 
    └── rest <== Restful interface
        ├── rest-cxf-contrib
        ├── rest-security
        └── rest-web
    ├── services
    ├── sketches
    ├── testsuite
    └── tools
        ├── codelab
        ├── dbextractor
        ├── dbpopulator
        ├── ddlgenerator
        ├── exporter
        └── importer 
    └── types

</pre></code>