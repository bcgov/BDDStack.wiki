Replace:
~~~~
node('master') {
	stage('Functional Test') {
	//the checkout is mandatory, otherwise functional test would fail
        echo "checking out source"
        echo "Build: ${BUILD_ID}"
        checkout scm
        dir('navunit') {
			try {
				sh './gradlew --debug --stacktrace phantomJsTest'
			} finally { 
				archiveArtifacts allowEmptyArchive: true, artifacts: 'build/reports/**/*'
			}
        }
    }
}
~~~~
with
~~~~
node('bddstack') {
	stage('Functional Test') {
	//the checkout is mandatory, otherwise functional test would fail
        echo "checking out source"
        echo "Build: ${BUILD_ID}"
        checkout scm
        dir('functional-tests') {
			try {
				sh './gradlew --debug --stacktrace chromeHeadlessTest'
			} finally { 
				archiveArtifacts allowEmptyArchive: true, artifacts: 'build/reports/**/*'
			}
        }
    }
}
~~~~
We have also enable firefoxHeadlessTest, but it requires a few more actions. We'll document this shortly.
