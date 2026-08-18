pipeline {
    agent none // Désactive l'agent au niveau global

    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timeout(time: 15, unit: 'MINUTES')
        disableConcurrentBuilds()
    }

    parameters {
        choice(name: 'ENVIRONMENT', choices: ['dev', 'test', 'prod'], description: 'Environnement cible')
        string(name: 'VERSION', defaultValue: '1.0.0', description: 'Version de l\'artefact')
        booleanParam(name: 'DRY_RUN', defaultValue: true, description: 'Mode simulation')
        string(name: 'CHANGE_REFERENCE', defaultValue: 'TICKET-404', description: 'Référence du ticket')
    }

    stages {
        stage('Contrôle & Outils (Agent AWS Lab)') {
            // Étape 4 : Exécution restreinte uniquement à l'agent étiqueté 'aws-lab'
            agent { label 'aws-lab' }
            steps {
                script {
                    def commitHash = sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
                    currentBuild.displayName = "#${BUILD_NUMBER}-${commitHash}"
                }
                echo "=== Vérification des dépendances sur l'agent aws-lab ==="
                sh '''
                    java -version
                    git --version
                    aws --version
                    ansible --version
                '''
            }
        }

        stage('Déploiement AWS (Agent AWS Lab)') {
            agent { label 'aws-lab' }
            steps {
                echo "Exécution des tâches d'infrastructure AWS sur l'agent dédié..."
                sh '''
                    echo "Environnement : ${ENVIRONMENT}"
                    echo "Dry-Run       : ${DRY_RUN}"
                '''
            }
        }

        stage('Déclenchement Job Aval') {
            agent any
            steps {
                echo "Appel du job aval sans transmettre de secrets..."
                // Étape 5 : Appel du job aval avec transmission des paramètres nécessaires uniquement
                build job: 'tp4-downstream-job',
                    parameters: [
                        string(name: 'TARGET_ENV', value: params.ENVIRONMENT),
                        string(name: 'TICKET_REF', value: params.CHANGE_REFERENCE)
                    ],
                    wait: true
            }
        }
    }
}
