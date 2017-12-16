In our testing we do incorporate more tools (at different stages).
Below is a listing of the common tools used on a daily basis. Each of the tools below can be used by a developer before the code gets committed to GitHub.

# Products Used
[BBD Stack](https://github.com/BCDevOps/BBDStack/)  
[SonarQube](http://sonarqube-tfrs-tools.pathfinder.gov.bc.ca/)  
[BootLint](https://github.com/twbs/bootlint#in-the-browser)  
[AChecker](https://achecker.ca/checker/index.php): A tool recommended on the [BC Government Accessibility](https://www2.gov.bc.ca/gov/content/home/accessibility) page  

Other tools that we use are related to Penetration/Security Testing, Performance Testing and REST API Testing.
A list of these is to follow shortly.

# Implementation
## SonarQube
To gain the most from your SonarQube installation review which other plugins you could potentially activate in order to get more scans done on your code. We have added the plugins below to our default OpenShift SonarQube install.
 
Administration --> system --> Update Center  
_Installed Plugins_ ( ...over and above the defaults)  
* CSS / SCSS / Less
* Web
