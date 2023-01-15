# Checkout source code

```groovy
stage('Clone'){
 steps {
  script {
       STAGE_NAME = "Clone"
       gitInfo = checkout([$class: 'GitSCM',
         branches: [[ name: BRANCH_NAME ]],
         userRemoteConfigs: [[
         credentialsId: '1234-5678-abcd',
         url:gitrepourl]]
       ])
       def git_short_verion = sh(
        script: 'git rev-parse --short HEAD'
        returnStdout: true).trim()

      echo "${REPONAME} Commit ID: $gitInfo.GIT_COMMIT"
      APP_VERSION=env.BUILD_NUMBER+'_'+ git_short_version
      println gitInfo
      
      try {
         def pom = readMavenPom file: 'pom.xml'
         pomMap['group_id'] = pom.groupId
         pomMap['version'] = env.BUILD_NUMBER
         pomMap['artifactId'] = pom.artifactId
      } catch (e) {
         error "Unable to read file, Error :${e}"
      }
   }
 }
}
```