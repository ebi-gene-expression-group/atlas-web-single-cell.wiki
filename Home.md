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

There are other helper repositories configured as Git submodules such as different Gradle profiles we share across projects (i.e. development, testing and production), some front-end packages shared with bulk Expression Atlas that need some tweaks in each project and relational SQL schemas to create the testing in-memory H2 database. More details can be found in the `.gitmodules` file.

Create an `atlas` directory and clone both repos:
```bash
mkdir atlas
cd atlas
git clone --recurse-submodules https://github.com/ebi-gene-expression-group/atlas-web-core.git
git clone --recurse-submodules https://github.com/ebi-gene-expression-group/atlas-web-single-cell.git
```

**IMPORTANT**: `atlas-web-single-cell` needs for `atlas-web-core` to be installed in the same path as specified in [`settings.gradle`](https://github.com/ebi-gene-expression-group/atlas-web-single-cell/blob/master/settings.gradle).

In order to ensure the sanity of the stack, it’s a good idea to run unit tests (by convention we append the suffix `Test` to our unit tests and `IT` to our integration tests):
```bash
cd atlas-web-core
./gradlew -PtestResultsPath=ut test --tests *Test
```

```bash
cd atlas-web-single-cell
./gradlew -PtestResultsPath=ut test --tests *Test
```

You should see the following in the last lines of Gradle’s output in either case:
```bash
...
BUILD SUCCESSFUL in 28s
5 actionable tasks: 5 executed
<-------------> 0% WAITING
```

In order to run integration tests and the application proper we’ll need to prepare the data files, PostgreSQL and Solr.

Data files
==========
The web application requires some files that live outside the classpath at startup (e.g. properties of supported species) and others over the lifetime of the application (e.g. experiment files). All the critical paths are defined in [`uk.ac.ebi.atlas.configuration.BasePathsConfig`](https://github.com/ebi-gene-expression-group/atlas-web-core/blob/master/src/main/java/uk/ac/ebi/atlas/configuration/BasePathsConfig.java) and [`uk.ac.ebi.atlas.SingleCellFilePathConfig`](https://github.com/ebi-gene-expression-group/atlas-web-single-cell/blob/master/src/main/java/uk/ac/ebi/atlas/configuration/SingleCellFilePathConfig.java) (in `atlas-web-core` and `atlas-web-single-cell, respectively).

The data files needed for the application to run are expected to be located at `$HOME/ATLAS3.TEST/integration-test-data` as specified in Gradle’s development environment file, [`profile-dev.gradle`](https://github.com/ebi-gene-expression-group/atlas-web-build-profiles/blob/master/profile-dev.gradle). This can be changed if it doesn’t suit your setup. A test data bundle can be downloaded from http://ftp.ebi.ac.uk/pub/databases/microarray/data/atlas/test/integration-test-data/. We recommend `lftp` for this, as it’s got a `mirror` command:
```bash
lftp ftp.ebi.ac.uk/pub/databases/microarray/data/atlas/test/integration-test-data/ -e 'mirror . $HOME/ATLAS3.TEST/integration-test-data'
```

Some of the downloaded data won’t be used by Single Cell Expression Data, since we keep data for both bulk and single cell experiments together. At the moment there are no plans to split them.

PostgreSQL
==========
Download the pre-loaded PG data archive from http://ftp.ebi.ac.uk/pub/databases/microarray/data/atlas/test/pgdata-scxa.tgz. Uncompress it to a location of your choice and create a Docker container mounting the directory on `/var/lib/postgresql/data/pgdata`:

```bash
docker run --name scxa-pg10 -e POSTGRES_USER=atlas3dev -e POSTGRES_PASSWORD=atlas3dev -e POSTGRES_DB=gxpatlasloc -d -p 5432:5432 -e PGDATA=/var/lib/postgresql/data/pgdata -v <the-dir-where-you-extracted-pg-archive>:/var/lib/postgresql/data/pgdata postgres:10.4-alpine
```

**WARNING**: In order to reduce the load time of datasets into the DB, there are some Postgres-specific settings we’re using such as table partitioning and disabling [WALs](https://www.postgresql.org/docs/10/runtime-config-wal.html). A forceful or regular termination of the Docker process may cause data integrity issues and full tables to be cleared when you restart your container. To avoid this, remember to alway stop the Postgres process manually before stopping Docker:
```bash
docker exec -it scxa-pg10 bash -c "su -c 'pg_ctl stop -m fast' postgres"
docker stop scxa-pg10
```

**IMPORTANT**: The database connection credentials must match the properties in [`profile-dev.gradle`](https://github.com/ebi-gene-expression-group/atlas-web-build-profiles/blob/master/profile-dev.gradle), which are used to filter the `jdbc.properties` file. If you can’t expose port 5432 in your host machine modify [`uk.ac.ebi.atlas.configuration.JdbcConfig`](https://github.com/ebi-gene-expression-group/atlas-web-core/blob/master/src/main/java/uk/ac/ebi/atlas/configuration/JdbcConfig.java).

Solr
====

