Deployment can be quite easy if you follow these steps.


### Some dependencies ###

Before we start running some scripts you will need to have installed [Maven](https://maven.apache.org/index.html).

#### Maven ####

Start by downloading the [current stable Maven release](https://maven.apache.org/download.cgi) and reading through the [instalation guide](https://maven.apache.org/install.html).

#### Install ####

`mvn clean install`

Will automatically download and install all the aditional [dependencies](https://github.com/e-ucm/rage-analytics-tracker/blob/master/pom.xml#L216) required by this module.

#### Test ####

`mvn clean test`

If you want to [contribute](https://github.com/e-ucm/rage-analytics-tracker/wiki/Contributing) with pull requests you should always run this command prior to creating the pull request to assure that your changes haven't broken any tests. [Travis CI](https://travis-ci.org/e-ucm/rage-analytics-tracker) will automatically do this for you when the pull request is created. If the tests aren't passed successfully the pull request will not be considered ready and won't be accepted.

Congratulations, you've finished deploying rage-analytics-tracker module!