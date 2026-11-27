
pipeline {
    agent any

    options {
        disableConcurrentBuilds()
    }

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
                    sh 'docker compose up -d'
                }
            }
        }

        stage('Tests') {
            steps {
                sh '''
                    READY=0

                    for i in 1 2 3 4 5
                    do
                        echo "Tentative $i sur 5"

                        if curl -fsS --max-time 5 http://localhost:3001/items
                        then
                            READY=1
                            break
                        fi

                        if [ "$i" -lt 5 ]; then
                            sleep 10
                        fi
                    done

                    if [ "$READY" -ne 1 ]; then
                        echo "Application indisponible"
                        exit 1
                    fi

                    TACHE="recette-$BUILD_NUMBER"

                    curl -fsS --max-time 10 -X POST http://localhost:3001/items \
                        -H "Content-Type: application/json" \
                        -d "{\\"name\\":\\"$TACHE\\"}"

                    RESULTAT=$(curl -fsS --max-time 10 http://localhost:3001/items)

                    echo "$RESULTAT"

                    if echo "$RESULTAT" | grep -Fq "\\"name\\":\\"$TACHE\\""
                    then
                        echo "TEST REUSSI : $TACHE"
                    else
                        echo "TEST ECHOUE"
                        exit 1
                    fi
                '''
            }
        }

        stage('Validation') {
            steps {
                sh '''
                    docker tag $IMAGE:$BUILD_NUMBER $IMAGE:valide
                    docker push $IMAGE:valide
                '''
            }
        }

        stage('Nettoyage') {
            steps {
                dir('deploy/recette') {
                    sh 'docker compose down -v'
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

