```groovy
pipeline {
    agent { label 'master' }

    tools {
        maven 'MVN_HOME'
    }

    environment {
        NEXUS_VERSION = 'nexus3'
        NEXUS_PROTOCOL = 'http'
        NEXUS_URL = '16.178.122.156:8081'
        NEXUS_REPOSITORY = 'soanrqube'
        NEXUS_CREDENTIAL_ID = 'nexus_keygen'

        TOMCAT_URL = 'http://3.106.136.199:8080'
        TOMCAT_CREDENTIAL_ID = 'tomcat_deployer'
    }

    stages {
        stage('Clone Code') {
            steps {
                git 'https://github.com/betawins/sabear_simplecutomerapp.git'
            }
        }

        stage('Maven Build') {
            steps {
                sh '''
                    mvn clean package -Dmaven.test.failure.ignore=true
                    ls -lh target/*.war
                '''
            }
        }

        stage('Publish to Nexus') {
            steps {
                script {
                    def pom = readMavenPom file: 'pom.xml'

                    if (pom.packaging != 'war') {
                        error "Expected WAR packaging, found: ${pom.packaging}"
                    }

                    def warFiles = findFiles(glob: 'target/*.war')

                    if (warFiles.length == 0) {
                        error 'No WAR file found in target/'
                    }

                    nexusArtifactUploader(
                        nexusVersion: NEXUS_VERSION,
                        protocol: NEXUS_PROTOCOL,
                        nexusUrl: NEXUS_URL,
                        groupId: pom.groupId,
                        artifactId: pom.artifactId,
                        version: pom.version,
                        repository: NEXUS_REPOSITORY,
                        credentialsId: NEXUS_CREDENTIAL_ID,
                        artifacts: [
                            [
                                artifactId: pom.artifactId,
                                classifier: '',
                                file: warFiles[0].path,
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

                    echo 'Nexus upload completed.'
                }
            }
        }

        stage('Deploy to Tomcat') {
            steps {
                script {
                    def warFiles = findFiles(glob: 'target/*.war')

                    if (warFiles.length == 0) {
                        error 'No WAR file found. Deployment stopped.'
                    }

                    deploy(
                        adapters: [
                            tomcat9(
                                credentialsId: TOMCAT_CREDENTIAL_ID,
                                path: '',
                                url: TOMCAT_URL
                            )
                        ],
                        contextPath: null,
                        war: warFiles[0].path
                    )

                    echo 'Tomcat deployment completed.'
                }
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Build, Nexus upload and Tomcat deployment completed.'
        }
        failure {
            echo 'FAILURE: Check the failed pipeline stage.'
        }
        always {
            echo 'Pipeline execution finished.'
        }
    }
}
```
