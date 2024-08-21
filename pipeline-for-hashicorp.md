```Jenkins.groovy
pipeline {
    agent any

    environment {
        VAULT_ADDR = 'http://vault.example.com:8200'  // Vault server address
        VAULT_TOKEN = credentials('vault-token-id')   // Jenkins credentials ID for Vault token
    }

    stages {
        stage('Retrieve Secrets') {
            steps {
                script {
                    // Define a function to get secrets from Vault
                    def getVaultSecret = { secretPath, key ->
                        def secret = sh(
                            script: "curl -s --header 'X-Vault-Token:${VAULT_TOKEN}' ${VAULT_ADDR}/v1/${secretPath}",
                            returnStdout: true
                        ).trim()
                        def secretJson = readJSON(text: secret)
                        return secretJson.data[key]
                    }

                    // Retrieve secrets from Vault
                    def dbPassword = getVaultSecret('secret/data/myapp', 'db_password')
                    def apiKey = getVaultSecret('secret/data/myapp', 'api_key')

                    // Set secrets as environment variables
                    env.DB_PASSWORD = dbPassword
                    env.API_KEY = apiKey
                }
            }
        }

        stage('Use Secrets') {
            steps {
                echo "Using DB Password: ${env.DB_PASSWORD}"
                echo "Using API Key: ${env.API_KEY}"
                // Your build or deployment steps that use the secrets
            }
        }
    }

    post {
        always {
            echo "Pipeline completed."
        }
    }
}
```


```Jenkins.groovy
node {
    def vaultAddr = 'http://vault.example.com:8200'  // Vault server address
    def vaultToken = credentials('vault-token-id')   // Jenkins credentials ID for Vault token

    def getVaultSecret = { secretPath, key ->
        def secret = sh(
            script: "curl -s --header 'X-Vault-Token:${vaultToken}' ${vaultAddr}/v1/${secretPath}",
            returnStdout: true
        ).trim()
        def secretJson = readJSON(text: secret)
        return secretJson.data[key]
    }

    try {
        stage('Retrieve Secrets') {
            // Retrieve secrets from Vault
            def dbPassword = getVaultSecret('secret/data/myapp', 'db_password')
            def apiKey = getVaultSecret('secret/data/myapp', 'api_key')

            // Set secrets as environment variables
            env.DB_PASSWORD = dbPassword
            env.API_KEY = apiKey
        }

        stage('Use Secrets') {
            echo "Using DB Password: ${env.DB_PASSWORD}"
            echo "Using API Key: ${env.API_KEY}"
            // Your build or deployment steps that use the secrets
        }
    } finally {
        echo "Pipeline completed."
    }
}
```