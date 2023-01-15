# Create JIRA

```groovy
stage('create jira'){
  steps {
    script {
      def summary = "Deployment - "+env.BUILD_NUMBER
      Map jiramap = ["projectKey": "CD",
          "branch": env.JOB_BASE_NAME
          "commitID": gitInfo.GIT_COMMIT,
          "summary": summary,
          "Ver No": env.BUILD_NUMBER,
          "DeploymentType": "CICD",
          "Nexus Artifact ID":"SampleApp",
          "Nexus Grp ID":"grouppath",
          "Git Repo URL": gitInfo.GIT_URL]
     createjiraticket(jiramap)
    }
  }
}
```


# Update JIRA

```
post {
  always {
    script {
    def status = currentBuild.currentResult == "SUCCESS" ? "SUCCESS" : "FAILED"
    Map jiramap = [
        "ENV" : "${env.ENV}",
        "status" : status,
        "JIRA_KEY" : "${env.JIRA_KEY}",
        "comment" : "update status",
        "APP_VERSION" : "${env.BUILD_NUMER}"
    ]
    updateJiraTicket(jiramap)
    }
  }
}
```