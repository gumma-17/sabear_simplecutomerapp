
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
        TOMCAT_URL = "http://15.135.68.114:8080"
        TOMCAT_CREDENTIAL_ID = "tomcat_credentials"
    }

    stages {

        // Stage 1: Clone source code
        stage("clone code") {
            steps {
                git 'https://github.com/betawins/sabear_simplecutomerapp.git'
            }
        }

        // Stage 2: Maven build
        stage("mvn build") {
            steps {
                sh 'mvn clean package -Dmaven.test.failure.ignore=true'

                sh 'echo "Checking WAR file..."'
                sh 'ls -lh target/*.war'
            }
        }

        // Stage 3: Publish artifact to Nexus
        stage("publish to nexus") {
            steps {
                script {

                    def pom = readMavenPom file: "pom.xml"

                    def filesByGlob = findFiles(
                        glob: "target/*.${pom.packaging}"
                    )

                    if (filesByGlob.length == 0) {
                        error "No build artifact found in target directory"
                    }

                    def artifactPath = filesByGlob[0].path

                    echo "Artifact: ${artifactPath}"
                    echo "Group ID: ${pom.groupId}"
                    echo "Artifact ID: ${pom.artifactId}"
                    echo "Version: ${pom.version}"

                    if (fileExists(artifactPath)) {

                        nexusArtifactUploader(
                            nexusVersion: NEXUS_VERSION,
                            protocol: NEXUS_PROTOCOL,
                            nexusUrl: NEXUS_URL,
                            groupId: pom.groupId,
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
                                    file: "pom.xml",
                                    type: "pom"
                                ]
                            ]
                        )

                    } else {
                        error "Artifact not found: ${artifactPath}"
                    }
                }
            }
        }

        // Stage 4: Deploy WAR to Tomcat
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

                    echo "Application deployed successfully to Tomcat!"
                }
            }
        }
    }
}
