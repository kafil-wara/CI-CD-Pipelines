pipeline {
    agent { label 'docker-build-machine' }

    parameters {
        string(name: 'REPO_NAME', description: 'Name of the repository', defaultValue: 'redacted-sample-api')
        string(name: 'BRANCH_NAME', description: 'Branch to build from', defaultValue: 'develop')
        string(name: 'AWS_REGION', description: 'AWS region', defaultValue: 'ap-southeast-1')
        string(name: 'AWS_ACCOUNT_ID', description: 'AWS Account ID', defaultValue: '123456789012')
        string(name: 'IMAGE_TAG', description: 'Tag for the Docker image', defaultValue: 'test')
    }

    environment {
        ECR_REPO = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/${REPO_NAME}"
        DOCKER_IMAGE = "${env.ECR_REPO}:${IMAGE_TAG}"
        GOOGLE_CHAT_WEBHOOK = credentials('google_chat_webhook')
    }

    stages {
        stage('Checkout') {
            steps {
                echo "Checking out branch ${params.BRANCH_NAME} from repository ${params.REPO_NAME}..."
                checkout scm: [$class: 'GitSCM', 
                    branches: [[name: "*/${params.BRANCH_NAME}"]],
                    userRemoteConfigs: [[
                        url: 'https://redacted@bitbucket.org/redacted/$REPO_NAME.git',
                        credentialsId: 'bitbucket-creds'
                    ]]]
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    def dockerFilePath = sh(
                        script: "find . -name Dockerfile -print -quit",
                        returnStdout: true
                    ).trim()

                    if (dockerFilePath) {
                        def dockerFileDir = dockerFilePath.replace('/Dockerfile', '')
                        echo "Dockerfile found at: ${dockerFilePath}"
                        echo "Building Docker image ${env.DOCKER_IMAGE}..."

                        sh "docker build -t ${env.DOCKER_IMAGE} -f ${dockerFilePath} ${dockerFileDir}"
                    } else {
                        error("Dockerfile not found!")
                    }
                }
            }
        }

        stage('Unit Test') {
            steps {
                echo "Configure Unit tests and add to the pipeline"
                script {
                    echo "DEFAULT PASS as no unit tests configured"
                }
            }
        }


        stage('Login to AWS ECR') {
            steps {
                echo "Logging in to AWS ECR..."
                withCredentials([[$class: 'AmazonWebServicesCredentialsBinding', credentialsId: 'ECR-TEST']]) {
                    sh """
                    aws ecr get-login-password --region ${params.AWS_REGION} | docker login --username AWS --password-stdin ${env.ECR_REPO}
                    """
                }
            }
        }

        stage('Push Docker Image to ECR') {
            steps {
                echo "Pushing Docker image ${env.DOCKER_IMAGE} to ECR..."
                script {
                    def pushOutput = sh(
                        script: "docker push ${env.DOCKER_IMAGE}",
                        returnStdout: true
                    ).trim()
                    echo "Docker push output:\n${pushOutput}"

                    // Extract the digest (e.g., sha256:abc123...)
                    def digestMatch = pushOutput =~ /digest:\s(sha256:[a-f0-9]+)/
                    if (digestMatch) {
                        env.IMAGE_DIGEST = digestMatch[0][1]
                        echo "Image digest captured: ${env.IMAGE_DIGEST}"
                    } else {
                        error("Failed to capture the image digest.")
                    }
                }
            }
        }


        stage('Scan Docker Image') {
            steps {
                echo "Initiating scan for Docker image ${env.DOCKER_IMAGE}..."
                withCredentials([[$class: 'AmazonWebServicesCredentialsBinding', credentialsId: 'ECR-TEST']]) {
                    script {
                        // Start the image scan - disabled scan on push as sometimes starting the scan takes time, resulting in ScanNotFound Exception

                        def startScanCommand = """
                            aws ecr start-image-scan \
                            --repository-name ${params.REPO_NAME} \
                            --image-id imageDigest=${env.IMAGE_DIGEST},imageTag=${params.IMAGE_TAG} \
                            --region ${params.AWS_REGION}
                        """
                        def startScanOutput = sh(script: startScanCommand, returnStdout: true).trim()
                        echo "Scan initiated: ${startScanOutput}"

                        // Wait for the scan to complete
                        def waitCommand = """
                            aws ecr wait image-scan-complete \
                            --repository-name ${params.REPO_NAME} \
                            --image-id imageDigest=${env.IMAGE_DIGEST},imageTag=${params.IMAGE_TAG} \
                            --region ${params.AWS_REGION}
                        """
                        sh(script: waitCommand)
                        echo "Scan completed for image ${env.DOCKER_IMAGE}."

                        // Fetch the scan findings
                        def describeCommand = """
                            aws ecr describe-image-scan-findings \
                            --repository-name ${params.REPO_NAME} \
                            --image-id imageDigest=${env.IMAGE_DIGEST},imageTag=${params.IMAGE_TAG} \
                            --region ${params.AWS_REGION}
                        """
                        def describeOutput = sh(script: describeCommand, returnStdout: true).trim()
                        echo "Scan findings: ${describeOutput}"

                        // Save findings in the environment for later use
                        env.SCAN_FINDINGS = describeOutput
                    }
                }
            }
        }

        stage('Cleanup') {
            steps {
                echo "Cleaning up local Docker images..."
                sh "docker rmi ${env.DOCKER_IMAGE}"
            }
        }
    }

    post {
        always {
            script {
                def statusIcons = [SUCCESS: '\u2705', UNSTABLE: '\u26a0', FAILURE: '\u274c']
                def colors = [SUCCESS: '#5DBCD2', UNSTABLE: '#aca620', FAILURE: '#ff0000']
                def buildResult = currentBuild.currentResult
                env.BUILD_STATUS_ICON = statusIcons[buildResult] ?: '\u1F648'
                env.BUILD_STATUS_COLOR = colors[buildResult] ?: '#000000'
            }
        }
        success {
            googlechatnotification message:"""${env.BUILD_STATUS_ICON} Build *${currentBuild.currentResult}* of *${params.REPO_NAME}* Branch: *${params.BRANCH_NAME}*\nDocker image ${env.DOCKER_IMAGE} pushed to ECR and scanned successfully.\n\nScan Findings:\n```\n${env.SCAN_FINDINGS}\n```\n\n(<${env.BUILD_URL}|Details>)""", 
            url: env.GOOGLE_CHAT_WEBHOOK
        }

        failure {
            script {
                def consoleLog = currentBuild.rawBuild.getLog(1000).join('\n')
                def errorLogs = consoleLog.split('\n').findAll { it =~ /(?i)ERROR/ }.join('\n')
                env.ERROR_LOGS = errorLogs ?: "No ERROR logs found."
            }

            googlechatnotification message:""" ${env.BUILD_STATUS_ICON} Build *${currentBuild.currentResult}* of *${params.REPO_NAME}* Branch: *${params.BRANCH_NAME}*\nErrors: ``` ${env.ERROR_LOGS} ``` (<${env.BUILD_URL}|Details>) """, 
            url: env.GOOGLE_CHAT_WEBHOOK
        }
    }
}
