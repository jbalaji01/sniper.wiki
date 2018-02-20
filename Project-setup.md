Welcome to the sniper wiki!

## Sniper specific

Download files.zip from google drive.  This file contains audio and doc files that can be uploaded into our app.
**Important ** Donot unzip or place these audio, doc files into our project folder.

## Install
http://www.jhipster.tech/installation/

5 steps under Local installation with Yarn (recommended for normal users)

Quick setup when using Angular

1) Create sample project at website https://start.jhipster.tech/
2) Run “mvnw” in a cmd prompt window.  
   In another window, run “yarn install” (once per project)
   And then “yarn start”

## Setup
* Add roles into JHI_AUTHORITY table 


## Already made the change and checked into github
* add roles in security/AuthoritiesConstants.java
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
* * jhipster import-jdl model.jdl


