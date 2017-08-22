# Overview
The PhenoMeNal Portal is also branded as [PhenoMeNal Gateway](https://portal.phenomenal-h2020.eu/home), that allows users to deploy their own Cloud Research Environment on different cloud platforms. At the moment, the PhenoMeNal Portal now supports OpenStack, Amazon Web Services, and Google Cloud Engine. More cloud platforms will be supported in future release, for example, Microsoft Azure. 

# Infrastructure of the PhenoMeNal Portal
The PhenoMeNal Portal now consists a number of components which has been containerised in docker containers and has been running in Kubenetes cluster.

## Kubenetes Cluster
Kubernetes (commonly referred to as "K8s") is an open-source system for automating deployment, scaling and management of containerised applications. It aims to provide a platform for automating deployment, scaling, and operations of application containers across clusters of hosts. It supports a range of container tools, including Docker. The current PhenoMeNal Kubenetes cluster is running Docker container tool.

In order to set up the Kubenetes cluster, the helm deployment settings are required to be defined. [https://github.com/phnmnl/helm-charts](https://github.com/phnmnl/helm-charts) is the helm deployment setting for the PhenoMeNal Kubenetes cluster.

## Main Frontend for Portal + App Library + Wiki
The main frontend for Portal + App Library + Wiki is a web interface that is publicly hosted at [https://portal.phenomenal-h2020.eu/](https://portal.phenomenal-h2020.eu/home). Its development version of the PhenoMeNal portal is hosted at [https://portaldev.phenomenal-h2020.eu/](https://portaldev.phenomenal-h2020.eu/home)

* Languages used: Angular 2+, HTML5, CSS3
* Code Base Repo: [https://github.com/phnmnl/ng2-phenomenal-portal](https://github.com/phnmnl/ng2-phenomenal-portal)
* Container Repo: [https://github.com/phnmnl/container-phenomenal-portal](https://github.com/phnmnl/container-phenomenal-portal)

The main frontend for Portal + App Library + Wiki is a Single Page Application (SPA) developed by using a Javascript framework called Angular (Formerly known as Angular 2+) supported by Google. This Javascript framework enables fast application development, fast web page rendering, taking advantages of using Model-View-Controller concept and it is ideal for responsive application development. 

The Main Frontend provides a web interface that allows users to deploy Cloud Research Environment, searching for tutorials and applications within the PhenoMeNal Portal by making AJAX calls to the backend components of the PhenoMeNal Portal. The Backend components includes the following AAP, App Library PHP middleware, User and Audit database, Github Wiki Caching middleware.

## AAP
AAP stands for Authentication and Authorisation Protocol which is developed and maintained by [Elixir](https://www.elixir-europe.org/). It is a Single Sign-On facility that allows users to register and login to the PhenoMeNal Portal with their existing accounts. At the moment, AAP Supports institutional account, ORCHID, LinkedIn, and Google account. 

* Languages used: Java 8, Spring Boot, Spring MVC
* Code Base Repo: TBA
* Container Repo: N/a

APP is hosted in the PhenoMeNal Kubenetes cluster. It must be hosted within the Elixir cloud infrastructure. The PhenoMeNal Portal will redirect the users to the APP web interface where users can login with their own accounts. Once a user was logged in, the user would be returning back to the PhenoMeNal Portal main frontend with a valid JWT token (JSON Web Token) which can be used to trigger API calls for Cloud Research Environment deployment.

## App Library PHP Middleware
App Library PHP middleware is a software programme that constantly fetches README.md of containerised applications from the PhenoMeNal GitHub Repository. Each developer who is responsible for the containerisation of applications must write README.md and place it at the top of the directory in the master branch. App Library PHP middleware will then be able to fetch and parse the information within README.md and return them back as JSON responses. The PhenoMeNal main frontend portal will then consume the JSON responses and display information accordingly.

* Languages used: PHP 5
* Code Base Repo: [https://github.com/phnmnl/php-phenomenal-portal-app-library](https://github.com/phnmnl/php-phenomenal-portal-app-library)
* Container Repo: [https://github.com/phnmnl/container-phenomenal-portal-app-library](https://github.com/phnmnl/container-phenomenal-portal-app-library)

The App Library PHP middleware will not be updated automatically. The administrator is required to add a new repo directory to the config file, a command will then need to be run for caching README.md at the middleware. For further information please visit [App Library PHP middleware](https://github.com/phnmnl/php-phenomenal-portal-app-library) 

## User and Audit Metadata Backend
The User and Audit Metadata backend is a PHP middleware that handle requests from the PhenoMeNal Portal main frontend, including fetching user and audit metadata, adding user and audit metadata to the database. The user and audit metadata are generated through the use of the PhenoMeNal Portal. For example, the agreement and term and conditions of users will be recorded in the User and Audit Metadata MySQL database when a user agrees the terms before using the PhenoMeNal Portal.

* Languages used: PHP 7.1, SLIM Framework
* Code Base Repo: [https://github.com/phnmnl/portal-metadata-backend](https://github.com/phnmnl/portal-metadata-backend)
* Container Repo: [https://github.com/phnmnl/container-portal-metadata-backend](https://github.com/phnmnl/container-portal-metadata-backend)

This code base is developed using PHP 7.1 and SLIM framework. For the reference of how SLIM framework works, please refers to [https://www.slimframework.com/](https://www.slimframework.com/).

## User and Audit Metadata MySQL database
The User and Audit Metadata MySQL database provides the persistence for User and Audit Metadata which are generated through the use of the PhenoMeNal Portal. MySQL database settings have been extracted and stored in the helm deployment setting, which can be easily modified by the administrator.

## Github Wiki Caching middleware
Github Wiki Caching middleware is a software programme that constantly fetches the content of Wiki from [a PhenoMeNal GitHub Repository](https://github.com/phnmnl/phenomenal-h2020/wiki). Github Wiki Caching middleware will then be able to fetch and parse the information within Wiki and return them back as JSON responses. The PhenoMeNal main frontend portal will then consume the JSON responses and display information accordingly.

* Languages used: PHP 5
* Code Base Repo: [https://github.com/phnmnl/php-phenomenal-portal-wiki](https://github.com/phnmnl/php-phenomenal-portal-wiki)
* Container Repo: [https://github.com/phnmnl/container-phenomenal-portal-wiki](https://github.com/phnmnl/container-phenomenal-portal-wiki)

## Domain-specific Frontend to TSI Cloud Portal
Domain-specific Frontend to TSI Cloud Portal is web frontend offered by TSI Cloud Portal. It has similar functionality as the PhenoNeNal main frontend.

* Languages used: Angular 2+, HTML5, CSS3
* Code Base Repo: TBA
* Container Repo: N/a
