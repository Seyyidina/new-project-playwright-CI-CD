pipeline {
    parameters {
        choice(name: 'Navigateur', choices: ['chromium', 'firefox', 'webkit'], description: 'Choix de Navigateur')
        booleanParam(name: 'is_all_nav', defaultValue: true, description: 'Lancer dans tous les navigateurs')
        choice(name: 'tag', choices: ['@smoke', '@ete'], description: 'Selon le tag')
    
    }
    agent {
        docker
        {
            image 'mcr.microsoft.com/playwright:v1.61.0-noble'
            args '-u=root --entrypoint='
        }
    }

    stages {
        stage('Installation des dépendances') {
            steps {
                sh 'npm install'
            }
        
        }
        stage('lancer le test') {
            steps {
                script {
                    if (params.is_all_nav) {
                        sh 'npx playwright test' + ' --grep "' + params.tag + '"'
                    }
                    else {
                        sh 'npx playwright test --grep "' + params.tag + '" --project="' + params.Navigateur + '"'

                    }
                }
            }
        }
    }
}
