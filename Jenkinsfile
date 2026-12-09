
pipeline {
    agent {
        label "master"
    }

    tools {
        maven "MVN_HOME"
    }

    environment {
        // Nexus configuration
        NEXUS_VERSION = "nexus3"
        NEXUS_PROTOCOL = "http"
        NEXUS_URL = "16.178.122.156:8081"
        NEXUS_REPOSITORY = "soanrqube"
        NEXUS_CREDENTIAL_ID = "nexus_keygen"

        // Tomcat configuration
        TOMCAT_URL = "http://3.106.136.199:8080"
        TOMCAT_CREDENTIAL_ID = "tomcat_credentials"
    }

    stages {

        // Stage 1: Clone GitHub repository
        stage("Clone Code") {
            steps {
                git 'https://github.com/betawins/sabear_simplecutomerapp.git'
            }
        }

        // Stage 2: Build application using Maven
        stage("Maven Build") {
            steps {
                sh '''
                    echo "Starting Maven build"

                    mvn clean package -Dmaven.test.failure.ignore=true

                    echo "Checking generated WAR file"

                    ls -lh target/*.war
                '''
            }
        }

        // Stage 3: Publish WAR to Nexus
        stage("Publish to Nexus") {
            steps {
                script {

                    def pom = readMavenPom file: "pom.xml"

                    if (pom.packaging != "war") {
                        error "Application packaging is not WAR: ${pom.packaging}"
                    }

                    def filesByGlob = findFiles(
                        glob: "target/*.war"
                    )

                    if (filesByGlob.length == 0) {
                        error "WAR file not found"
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

                    echo "Successfully uploaded artifact to Nexus"
                }
            }
        }

        // Stage 4: Deploy WAR directly to Tomcat
        stage("Deploy to Tomcat") {
            steps {
                script {

                    def warFile = findFiles(
                        glob: "target/*.war"
                    )

                    if (warFile.length == 0) {
                        error "WAR file not found. Deployment aborted."
                    }

                    echo "Deploying WAR: ${warFile[0].path}"

                    deploy(
                        adapters: [
                            tomcat9(
                                credentialsId: TOMCAT_CREDENTIAL_ID,
                                path: '',
                                url: TOMCAT_URL
                            )
                        ],
                        contextPath: null,
                        war: warFile[0].path
                    )

                    echo "WAR deployed successfully using deployer account"
                }
            }
        }
    }

    // Pipeline result notifications (no separate Jenkins jobs)
    post {

        success {
            echo "SUCCESS: GitHub checkout, Maven build, Nexus upload and Tomcat deployment completed."
        }

        failure {
            echo "FAILURE: Pipeline execution failed. Check the stage logs."
        }

        always {
            echo "Pipeline execution finished."
        }
    }
}
