pipeline {
    agent any

    tools {
        maven 'MVN_HOME'
    }

    environment {
        NEXUS_VERSION = 'nexus3'
        NEXUS_PROTOCOL = 'http'
        NEXUS_URL = '52.63.13.147:8081'
        NEXUS_REPOSITORY = 'hiring-app-snapshots'
        NEXUS_CREDENTIAL_ID = 'nexus_keygen'
        SCANNER_HOME = tool 'sonar_scanner'
        TOMCAT_URL = 'http://52.63.13.147:8082'
    }

    stages {
        stage('1. Git Clone') {
            steps {
                git branch: 'feature-1.1',
                    url: 'https://github.com/Ashma-shaik15/sabear_simplecutomerapp.git'
            }
        }

        stage('2. SonarQube Integration') {
            steps {
                sh 'mvn -DBUILD_NUMBER=$BUILD_NUMBER -DskipTests compile'

                withSonarQubeEnv('sonarqube_server') {
                    sh '''
                        $SCANNER_HOME/bin/sonar-scanner \
                        -Dsonar.projectKey=SimpleCustomerAppKey \
                        -Dsonar.projectName=SimpleCustomerApp \
                        -Dsonar.sources=src \
                        -Dsonar.java.binaries=target/classes \
                        -Dsonar.exclusions=**/Test/**
                    '''
                }
            }
        }

        stage('3. Maven Compilation') {
            steps {
                sh 'mvn -DBUILD_NUMBER=$BUILD_NUMBER -Dmaven.test.failure.ignore=true clean package'
            }
        }

        stage('4. Nexus Artifactory') {
            steps {
                script {
                    def pom = readMavenPom file: 'pom.xml'
                    def warFile = "target/${pom.artifactId}-${BUILD_NUMBER}-SNAPSHOT.war"

                    if (!fileExists(warFile)) {
                        error "WAR file not found: ${warFile}"
                    }

                    nexusArtifactUploader(
                        nexusVersion: NEXUS_VERSION,
                        protocol: NEXUS_PROTOCOL,
                        nexusUrl: NEXUS_URL,
                        groupId: pom.groupId,
                        artifactId: pom.artifactId,
                        version: "${BUILD_NUMBER}-SNAPSHOT",
                        repository: NEXUS_REPOSITORY,
                        credentialsId: NEXUS_CREDENTIAL_ID,
                        artifacts: [
                            [
                                artifactId: pom.artifactId,
                                classifier: '',
                                file: warFile,
                                type: 'war'
                            ],
                            [
                                artifactId: pom.artifactId,
                                classifier: '',
                                file: 'pom.xml',
                                type: 'pom'
                            ]
                        ]
                    )
                }
            }
        }

        stage('5. Slack Notification') {
            steps {
                slackSend(
                    channel: '#jenkins-integration',
                    color: 'good',
                    message: "Build ${env.JOB_NAME} #${env.BUILD_NUMBER} is ready for Tomcat deployment."
                )
            }
        }

        stage('6. Deploy On Tomcat') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'tomcat-credentials',
                        usernameVariable: 'TOMCAT_USER',
                        passwordVariable: 'TOMCAT_PASSWORD'
                    )
                ]) {
                    sh '''
                        curl --fail --silent --show-error \
                        --user "$TOMCAT_USER:$TOMCAT_PASSWORD" \
                        --upload-file "target/SimpleCustomerApp-${BUILD_NUMBER}-SNAPSHOT.war" \
                        "$TOMCAT_URL/manager/text/deploy?path=/SimpleCustomerApp&update=true"
                    '''
                }
            }
        }
    }

    post {
        failure {
            slackSend(
                channel: '#jenkins-integration',
                color: 'danger',
                message: "Build ${env.JOB_NAME} #${env.BUILD_NUMBER} failed. Check Jenkins console output."
            )
        }
    }
}
