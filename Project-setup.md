Welcome to the sniper wiki!

## Sniper specific

Download files.zip from google drive.  This file contains audio and doc files that can be uploaded into our app.

**Important** Donot unzip or place these audio, doc files into our project folder.

## Install
http://www.jhipster.tech/installation/

5 steps under Local installation with Yarn (recommended for normal users)

Quick setup when using Angular

1) Create sample project at website https://start.jhipster.tech/
2) Run “mvnw” in a cmd prompt window.  
   In another window, run “yarn install” (once per project)
   And then “yarn start”

Latest version of github desktop
https://www.filehorse.com/download-github-desktop/


## Setup
* Add roles into JHI_AUTHORITY table.  These roles will vary in different projects
  * Administration -> Database -> Add following roles to  JHI_AUTHORITY table
    * ROLE_MANAGER
    * ROLE_EDITOR
    * ROLE_TRANSCRIPT

## Already made theses changes and checked into github
* add roles in /sniper/src/main/java/com/neemshade/sniper/security/AuthoritiesConstants.java
* Configure email 
http://www.jhipster.tech/tips/011_tip_configuring_email_in_jhipster.html

In resources/config/application*.yml the property jhipster.mail.base-url should be set to an URL that can be resolved by your end user.

In the above yml, set mail config with smtp.gmail.com, 25, user@gmail.com , password.

> ` mail:`

>          `host: smtp.gmail.com`

>          `port: 587`

>          `username: snipertranscribe@gmail.com`

>          `password: ***`

>          `protocol: smtp`

>          `properties.mail.smtp:`

>            `auth: true`

>            `starttls.enable: true`


* Make sure you run the app with the "yarn start" before proceeding to jdl entities generation.  If not, u may run into “module not found” config errors.
* Use jdl studio to create entity relationship  https://start.jhipster.tech/jdl-studio
* Create entity related files from jdl file :
  * jhipster import-jdl model.jdl
* Use this cmd to create module and router
  * ng g m new-module --routing
  * Add components, service and other artifacts in the new dir
  * Export the components in the index.ts file
  * Add SharedModule and Service to new-module.module.ts
  * Add routes to the new-module-routing.module.ts
  * Write ResolvePagingParams in routing module.  (see sample in generated entity)
  * Add NewModule to ../entity.module.ts
  * Update webapp\app\layouts\navbar\navbar.component.html

## Other tips
* In case of importing jdl file, u may face liquibase validation error.  Try the following
  * mvn liquibase:clearCheckSums "-Dliquibase.clearCheckSums=true"
  * mvn compile  liquibase:diff
    * Diff somehow didnot create diffs of the db.  Instead it dumped all the create stmt
    * I edited the changelog, commented create changesets, replaced with addColumn, dropColumn changesets
  * In github discard any change to older xml liquibase files.  That might fix the checksum issue
  * drop all tables
  * mvn liquibase:dropAll liquibase:update

* Log messages
  * Place following in src/main/resources/application.properties
    * logging.level.com.neemshade.sniper=DEBUG
  * In the class, use this logger
    * private final Logger log = LoggerFactory.getLogger(ExtTaskService.class);


* Nav bar update
  * src\main\webapp\app\layouts\navbar\navbar.component.html

* Screen goes blank
  * Check if [(ngModel)] is the culprit.   Add FormsModule
  * https://stackoverflow.com/questions/45896324/ngmodel-leaves-blank-screen-when-called

