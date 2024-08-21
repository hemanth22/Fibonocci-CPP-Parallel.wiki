```Jenkins.groovy
pipeline {
    agent any

    environment {
        SOURCE_BRANCH_NAME = 'master'
    }

    stages {
        stage("Initialization of Jenkins") {
            steps {
                sh '''
                echo "Initial step"
                ls
                ls $WORKSPACE/
                '''
            }
        }
        
        stage('Checkout SCM') {
            steps {
                script {
                    // Custom SCM configuration using GitSCM class with dynamic branch name
                    echo "Checking out the source code"
                    gitrepourl ="https://github.com/hemanth22/jenkins-terraform-v1.git"
                    def scmConfig = [$class: 'GitSCM',
                        branches: [[name: "${SOURCE_BRANCH_NAME}"]],
                        doGenerateSubmoduleConfigurations: false,
                        userRemoteConfigs: [[
                            url: ""+gitrepourl+"",  // Replace with your Git repository URL
                            credentialsId: '16aac721-d9ed-49c5-94e3-8e573e1c5f8e'  // Replace with your credentials ID if necessary
                        ]]
                    ]
                    def scmData = checkout(scmConfig)

                    // Get the commit date of the last commit
                    GIT_COMMIT_DATE = sh(returnStdout: true, script: 'git log -1 --format=%cd --date=iso').trim()

                    // Extracting and echoing Git branch, commit, and URL
                    echo "scmData.GIT_BRANCH=${scmData.GIT_BRANCH}"
                    echo "scmData.GIT_COMMIT=${scmData.GIT_COMMIT}"
                    echo "scmData.GIT_URL=${scmData.GIT_URL}"
                    commitId=sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
                    version=env.BUILD_NUMBER+'_'+commitId
                    println version
                    checkout([
                      $class: 'GitSCM',
                      branches: [[name: 'releasev3']],  // Specify the branch to check out
                      extensions: [[$class: 'RelativeTargetDirectory', relativeTargetDir: 'pipeline']],  // Checkout into 'pipeline' directory
                      userRemoteConfigs: [[credentialsId: '16aac721-d9ed-49c5-94e3-8e573e1c5f8e',  // Jenkins credentials ID
                      url: "https://github.com/hemanth22/fastapi-webhook-receiver.git" ]]
                    ])
                }
            }
        }

        stage('Build') {
            steps {
                echo "Building project. Last commit date: ${GIT_COMMIT_DATE}"
                sh '''
                ls $WORKSPACE/
                '''
                // Insert your build steps here, e.g., compiling code, running tests, etc.
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploying project. Last commit date: ${GIT_COMMIT_DATE}"
                // Insert your deployment steps here
                                sh '''
                ls $WORKSPACE/pipeline
                '''
            }
        }
    }

    post {
        always {
            echo "Pipeline completed. Last commit date was: ${GIT_COMMIT_DATE}"

            // Clean up the workspace
            deleteDir()
        }
    }
}
```