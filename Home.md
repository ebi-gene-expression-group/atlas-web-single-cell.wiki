Software requirements
=====================
- Java 11 (OpenJDK)
- Gradle 5.x
- Tomcat 8
- Solr 7.1 + ZooKeeper 3.4.10
- PostgreSQL 10 (via Docker)

I’ll divide the document into the following:
- Filesystem
- Postgres
- Solr
- Code repostiories

Code
====
The application is split into two modules:
- Atlas Web Core: business logic shared by both (bulk) Expression Atlas and Single Cell Expression Atlas
- Atlas Web Single Cell: logic specific to single cell experiments and the web layer

There are other helper repositories configured as Git submodules such as different Gradle profiles we share across projects (i.e. development, testing and production), some front-end packages shared with bulk Expression Atlas that need some tweaks in each project and relational SQL schemas to create the testing in-memory H2 database.

Create an `atlas` directory and clone both repos:
```bash
mkdir atlas
cd atlas
git clone --recurse-submodules https://github.com/ebi-gene-expression-group/atlas-web-core.git


Filesystem
==========
The web application requires some files that live outside the classpath reads certain files at startup (versions of ontologies used in annotations/gene decoration and supported species) and others over the lifetime of the application (e.g. download of experiment files). This is the current layout:
├── ontology
├── scxa
│   ├── admin
│   ├── expdesign
│   ├── magetab
│   │   ├── E-CURD-4
│   │   ├── E-EHCA-2
│   │   ├── E-GEOD-71585
│   │   ├── E-GEOD-81547
│   │   ├── E-GEOD-99058
│   │   └── E-MTAB-5061
│   ├── release-metadata.json
│   └── species-properties.json
│
└── solr
    ├── bioentities
    │   └── conf
    │       └── lang
    └── bulk-analytics
        └── conf
            └── lang

Postgres
========
Download the pre-loaded PG data archive from http://ftp.ebi.ac.uk/pub/databases/microarray/data/atlas/test/pgdata-scxa.tgz. Uncompress it to any directory you see fit and create a PG10 Docker container with it:

docker run --name scxa-pg10 -e POSTGRES_USER=atlas3dev -e POSTGRES_PASSWORD=atlas3dev -e POSTGRES_DB=gxpatlasloc -d -p 5432:5432 -e PGDATA=/var/lib/postgresql/data/pgdata -v <the-dir-where-you-extracted-pg-archive>:/var/lib/postgresql/data/pgdata postgres:10.4-alpine
