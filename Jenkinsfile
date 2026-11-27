pipeline {
    agent any

    environment {
        IMAGE = 'baderddinesayedi/taches'
        DOCKER_USER = 'baderddinesayedi'
    }

    stages {
        stage('Image') {
            steps {
                sh '''
                    docker build -t $IMAGE:$BUILD_NUMBER .
                    docker tag $IMAGE:$BUILD_NUMBER $IMAGE:recette
                '''
            }
        }

        stage('Push') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'docker_hub_pwd',
                        variable: 'DOCKER_PWD'
                    )
                ]) {
                    sh '''
                        set +x
                        echo "$DOCKER_PWD" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push $IMAGE:$BUILD_NUMBER
                    '''
                }
            }
        }

        stage('Recette') {
            steps {
                dir('deploy/recette') {
                    sh 'docker-compose up -d'
                }
            }
        }
    }

    post {
        always {
            sh 'docker logout'
        }
    }
}
