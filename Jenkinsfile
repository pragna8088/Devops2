pipeline {
    agent any

    tools {
        jdk 'jdk25'
    }

    stages {
        stage('SCM Synchronization') {
            steps {
                echo '📥 Pulling latest code changes from Git repository...'
                checkout scm
            }
        }

        stage('Static Verification') {
            steps {
                echo '🔍 Checking Maven project layout rules...'
                bat 'mvn validate'
            }
        }

        stage('Compilation & Automated Testing') {
            steps {
                echo '⚙️ Compiling class layers and verifying test logic stability...'
                bat 'mvn clean package'
            }
            post {
                always {
                    echo '📊 Publishing Unit Test trends to Jenkins Dashboard...'
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                echo '🔎 Running SonarQube static code analysis...'
                withSonarQubeEnv('SonarQube-Local') {
                    withCredentials([string(credentialsId: 'sonar-token-3', variable: 'SONAR_TOKEN')]) {
                        bat "mvn org.sonarsource.scanner.maven:sonar-maven-plugin:5.0.0.4389:sonar \"-Dsonar.host.url=http://localhost:9000\" \"-Dsonar.token=${SONAR_TOKEN.trim()}\" \"-Dsonar.projectKey=Devopci2\" \"-Dsonar.projectName=Devopci2\""
                    }
                }
            }
        }
    }

    post {
        success {
            echo '✅ CI Pipeline completed flawlessly! Code stability confirmed.'
        }
        failure {
            echo '❌ CI Pipeline broken. Check console logs for build failures or breaking test regressions.'
        }
    }
}
