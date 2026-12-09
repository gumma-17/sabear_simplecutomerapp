```groovy
pipeline {
    agent any

    tools {
        maven 'MVN_HOME'
    }

    environment {
        // Nexus configuration
        NEXUS_VERSION = 'nexus3'
        NEXUS_PROTOCOL = 'http'
        NEXUS_URL = '16.178.122.156:8081'
        NEXUS_REPOSITORY = 'sonarqube'
        NEXUS_CREDENTIAL_ID = 'nexus_keygen'

        // SonarQube configuration
        SCANNER_HOME = tool 'sonar_scanner'

        // Tomcat configuration
        TOMCAT_URL = 'http://3.106.136.199:8080'
        TOMCAT_CREDENTIAL_ID = 'tomcat_credentials'
    }

    stages {

        stage('Clone Code') {
            steps {
                // Checkout the branch configured in Jenkins SCM
                checkout scm
            }
        }

        stage('Maven Build') {
            steps {
                sh '''
                    echo "Starting Maven build"

                    mvn -Dmaven.test.failure.ignore=true clean install

                    echo "Checking build output"
                    ls -lh target/
                '''
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('sonarqube_server') {
                    sh '''
                        "$SCANNER_HOME/bin/sonar-scanner" \
                        -Dsonar.projectKey=Ncodeit \
                        -Dsonar.projectName=Ncodeit \
                        -Dsonar.projectVersion=2.0 \
                        -Dsonar.sources=src \
                        -Dsonar.java.binaries=target/classes \
                        -Dsonar.junit.reportPaths=target/surefire-reports
                    '''
                }
            }
        }

        stage('Publish to Nexus') {
            steps {
                script {
                    def pom = readMavenPom file: 'pom.xml'

                    def filesByGlob = findFiles(
                        glob: "target/*.${pom.packaging}"
                    )

                    if (filesByGlob.length == 0) {
                        error "No ${pom.packaging} artifact found in target/"
                    }

                    def artifactPath = filesByGlob[0].path

                    echo "Artifact: ${artifactPath}"
                    echo "Group ID: ${pom.groupId}"
                    echo "Artifact ID: ${pom.artifactId}"
                    echo "Version: ${pom.version}"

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
                                file: artifactPath,
                                type: pom.packaging
                            ],
                            [
                                artifactId: pom.artifactId,
                                classifier: '',
                                file: 'pom.xml',
                                type: 'pom'
                            ]
                        ]
                    )

                    echo 'Successfully uploaded artifact to Nexus'
                }
            }
        }

        stage('Deploy to Tomcat') {
            steps {
                script {
                    def warFiles = findFiles(
                        glob: 'target/*.war'
                    )

                    if (warFiles.length == 0) {
                        error 'WAR file not found. Tomcat deployment stopped.'
                    }

                    echo "Deploying WAR: ${warFiles[0].path}"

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

                    echo 'Successfully deployed WAR to Tomcat'
                }
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Checkout, Maven build, SonarQube analysis, Nexus upload and Tomcat deployment completed.'
        }

        failure {
            echo 'FAILURE: Pipeline failed. Check the failed stage console output.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
```
