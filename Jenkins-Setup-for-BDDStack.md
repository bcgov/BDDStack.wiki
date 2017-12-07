# Dockerfile for Jenkins Slave BDDStack (FYI)

[https://github.com/BCDevOps/openshift-tools/blob/master/provisioning/jenkins-slaves/bddstack/Dockerfile](Jenkins-slave-bddstack-dockerfile)

# Pipeline Example: 

~~~~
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
~~~~

# Configure Jenkins

1. (Optional) OpenShift Jenkins Sync Config
    In "Jenkins - Manage Jenkins - Config System" screen under "OpenShift Jenkins Sync" add the "openshift" namespace.
    This config will "auto configure" junkins kubernetes pods who's node name matches an image name in the
    openshift image stream. (i.e node(jenkins-slave-bddstack) will configure a kubernetes pod template with the name
    jenkins-slave-bddstack, since there is an image with the label "jenkins-slave" and name "jenkins-slave-bddstack" in the
    openshift image stream. The kunbernetes pod template is setup with default parameters, i.e. default max heap size, etc

    ![OpenShift Jenkins Sync Config](https://github.com/BCDevOps/BDDStack/blob/master/images/jenkins-openshift-sync-setup.jpeg)

2. Kubernetes Pod Template Config
    In "Jenkins - Manage Jenkins - Config System" screen under "Cloud - Kubernetes - Images" add a 
    "Kubernetes Pod Template". Note: Step 1 and a 1st pipeline execution will create the template 
    with default values. 
    You might want to update the Memory settings so.

    ![](https://github.com/BCDevOps/BDDStack/blob/master/images/jenkins-slave-bddstack-kubernetes-pod-template-config.jpeg)