Moving to use this new framework update is quite simple:
* Copy the repository files in a directory that works for you
* Copy the **groovy** directory from <_old testframework_>/src/test to <_**NEW** testframework_>/src/test
* Update the <_**NEW** testframework_>/src/test/resources/GebConfig.groovy and with your **baseUrl**.
* You can now run your tests.

* Before you start to run this in the Openshift Pipeline, make sure that the right JenkinsSlave image is used. Work with your devops to set this up.
