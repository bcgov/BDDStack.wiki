# Dockerfile for Jenkins Slave BDDStack (FYI)

https://github.com/BCDevOps/openshift-tools/blob/master/provisioning/jenkins-slaves/bddstack/Dockerfile

# Pipeline Example: 

~~~~
node('bddstack') {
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
      archiveArtifacts allowEmptyArchive: true, artifacts: 'build/test-results/**/*'
      junit 'build/test-results/**/*.xml'
    }
}
~~~~


1. Configure Jenkins

    Kubernetes Pod Template Config

    In "Jenkins - Manage Jenkins - Config System" screen under "Cloud - Kubernetes - Images" add a 
    "Kubernetes Pod Template". 

    Values to set: 
      
       Docker image: 172.50.0.2:5000/openshift/jenkins-slave-bddstack
       Arguments to pass to the command: ${computer.jnlpmac} ${computer.name}

    NOTE: You want to update the Memory settings to 4Gi Max memory.
    
    ![](https://github.com/BCDevOps/BDDStack/blob/master/images/bddstack-kubernet-pod-template.jpeg)

