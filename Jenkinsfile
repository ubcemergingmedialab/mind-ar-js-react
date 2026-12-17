pipeline {
    agent { label 'linux' }
    tools {
        // react-scripts 4 does not build on current Node.js.
        // Node 16 is end of life, but Node 17+ can't load the postcss 8.2.8 in package-lock.json
        // (the copy under postcss-safe-parser). Move to Node 18 once that is updated.
        nodejs '16'
    }

    options {
        // Stop a hung npm install from holding an executor
        timeout(time: 15, unit: 'MINUTES')
        // Same retention as the Unity Jenkinsfiles
        buildDiscarder(logRotator(numToKeepStr: '5', artifactNumToKeepStr: '1'))
    }

    stages {
        stage("Checkout"){
            steps {
                checkout scm
            }
        }
        stage("Install dependencies"){
            steps {
                sh 'npm ci'
            }
        }
        stage("Build"){
            steps {
                // CI=true would make Create React App fail the build on lint warnings.
                // CI=false stays only until those warnings are fixed.
                sh 'CI=false npm run build'
            }
        }
        stage("Archive"){
            steps {
                // Fingerprinting allows us to find where a build came from (ie archive files -> version)
                // allowEmptyArchive: false fails the build if no files match
                archiveArtifacts artifacts: 'build/**/*',
                                 fingerprint: true,
                                 allowEmptyArchive: false
            }
        }
    }
    post {
        cleanup {
            // Delete the whole workspace after every build, node_modules included, so the
            // agents don't run out of disk. cleanWs leaves the @tmp and @script folders next to
            // the workspace, so those are removed too. A cleanup problem never fails the build.
            catchError(buildResult: 'SUCCESS', stageResult: 'SUCCESS') {
                cleanWs(deleteDirs: true, notFailBuild: true)
                dir("${env.WORKSPACE}@tmp") { deleteDir() }
                dir("${env.WORKSPACE}@script") { deleteDir() }
            }
        }
    }
}
