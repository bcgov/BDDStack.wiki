BDDStack generates a series of reports as a result of the test run, but these reports are not all that easy to access.
The following describes a method to show the reports via a Jenkins menu entry, making access significantly easier.

![](https://raw.githubusercontent.com/BCDevOps/BDDStack/master/images/reportsjenkins.png)

1. Spock Report (Typically the best report to share with your Client)
1. GEB Test Results report (Typically the go to report for testers and developers)
1. The standard Jenkins JUnit report

In order to set this up you need to do the following:
1. Install the Jenkins [HTML Publisher Plugin](https://wiki.jenkins.io/display/JENKINS/HTML+Publisher+Plugin) 


