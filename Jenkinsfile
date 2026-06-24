pipeline {
    parameters {
        choice(name: 'Navigateur', choices: ['chromium', 'firefox', 'webkit'], description: 'Choix de Navigateur')
        booleanParam(name: 'is_all_nav', defaultValue: true, description: 'Lancer dans tous les navigateurs')
    }
    agent {
        docker
        {
            image 'mcr.microsoft.com/playwright:v1.59.1-noble'
            args '-u=root --entrypoint='
        }
    }

    stages {
        stage('Installation des dépendances') {
            steps {
                sh 'npm install'
                // sh 'npx playwright install'
            }
        
        }
        stage('lancer le test') {
            steps {
                script {
                    if (params.is_all_nav) {
                        sh ''
                        sh 'npx playwright test'
                    }
                    else {
                        sh 'npx playwright test --project="' + params.Navigateur + '"'

                    }
                }
            }
        }
    }
}
