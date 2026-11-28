pipeline {
    agent any

    triggers { githubPush() }

    options { disableConcurrentBuilds() }

    environment {
        IMAGE     = 'java-cicd-app'
        CONTAINER = 'java-cicd-app'
        PORT      = '8081'   // Jenkins already uses 8080
    }

    stages {
        stage('Test') {
            steps { sh 'mvn -B clean test' }
            post { always { junit 'target/surefire-reports/*.xml' } }
        }
        stage('Package') {
            steps { sh 'mvn -B package -DskipTests' }
        }
        stage('Build Image') {
            steps { sh 'docker build -t $IMAGE:$BUILD_NUMBER .' }
        }
        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f $CONTAINER || true
                    docker run -d --name $CONTAINER --restart unless-stopped -p $PORT:8080 $IMAGE:$BUILD_NUMBER
                '''
            }
        }
        stage('Health Check') {
            steps {
                sh 'curl --fail --silent --retry 15 --retry-delay 4 --retry-all-errors http://localhost:$PORT/actuator/health'
            }
        }
    }

    post {
        failure { sh 'docker logs --tail 50 $CONTAINER || true' }
    }
}
