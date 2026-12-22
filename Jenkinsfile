pipeline {
    agent any
    options {
        timestamps()
        disableConcurrentBuilds()
    }
    triggers { pollSCM('H/2 * * * *') }

    stages {
        stage('Build') {
            steps { sh 'mvn -B clean compile' }
        }
        stage('Test') {
            steps { sh 'mvn -B test' }
            post { always { junit 'target/surefire-reports/*.xml' } }
        }
        stage('Package') {
            steps {
                sh 'mvn -B package -DskipTests'
                archiveArtifacts artifacts: 'target/shopcalc.jar'
            }
        }
        stage('Docker Image') {
            steps { sh 'docker build -t shopcalc-175:${BUILD_NUMBER} .' }
        }
        stage('Approval') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    input message: "Deploy build ${env.BUILD_NUMBER}?", ok: 'Deploy'
                }
            }
        }
        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f shopcalc-175 || true
                    docker run -d --name shopcalc-175 --restart unless-stopped \
                      -e REG_NO=FA23-BSE-175 -p 8175:8080 shopcalc-175:${BUILD_NUMBER}
                '''
            }
        }
        stage('Smoke Test') {
            steps {
                sh '''
                    for pair in "5 36" "10 66"; do
                        set -- $pair
                        actual=$(curl -sf --retry 10 --retry-delay 2 --retry-all-errors "http://localhost:8175/score?x=$1")
                        echo "x=$1 expected=$2 actual=$actual"
                        test "$actual" = "$2"
                    done
                '''
            }
        }
    }

    post {
        success { echo "SUCCESS: build ${env.BUILD_NUMBER} deployed and verified" }
        failure { echo "FAILURE: build ${env.BUILD_NUMBER} failed, check the console log" }
        aborted { echo "ABORTED: build ${env.BUILD_NUMBER} was not approved" }
        always  { sh 'docker image prune -af' }
    }
}
