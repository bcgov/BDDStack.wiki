# Pipeline Example: 

node('jenkins-slave-bddstack') {

    try {

    	stage('validation') {

           echo "checking out source"

           checkout scm

           dir('functional-tests') {

              sh "./gradlew chromeHeadlessTest"

           }

        }

    } finally {

      archiveArtifacts allowEmptyArchive: true, artifacts: 'functional-tests/build/reports/**/*'

    } 
}


Configure Jenkins:
1. (Optional) 
    In "Jenkins - Manage Jenkins - Config System" screen under "OpenShift Jenkins Sync" add the "openshift" namespace.
    This config will "auto configure" junkins kubernetes pods who's who's node m=name matches an image name in the
    openshift image stream. (i.e node(Jenkins-slave-bddstack) will configure a kubernetes pod template with the name
    Jenkins-slave-bddstack, since there is an image with the label "Jenkins-slave" and name Jenkins-slave-bddstack in the
    openshift image stream. The kunbernetes pod template is setup with default parameters, i.e. default max heap size, etc

2.)
    In "Jenkins - Manage Jenkins - Config System" screen under "Cloud - Kubernetes - Images" add a 
    "Kubernetes Pod Template". Note: Step 1 and 1st execution of pipeline will create the template with default values. 
    You might want to update the Memory settings so.

    

