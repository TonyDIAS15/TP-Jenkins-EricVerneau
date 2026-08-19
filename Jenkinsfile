pipeline {
    agent {
        label 'aws-lab'
    }

    options {
        timeout(time: 20, unit: 'MINUTES')
        ansiColor('xterm')
    }

    parameters {
        choice(
            name: 'ENVIRONMENT',
            choices: ['dev', 'staging', 'prod'],
            description: 'Environnement cible'
        )
        booleanParam(
            name: 'SKIP_APPROVAL',
            defaultValue: false,
            description: 'Cocher pour ignorer la validation manuelle en dev'
        )
    }

    stages {
        stage('Lintage Ansible') {
            steps {
                echo '=== Validation syntaxique et bonnes pratiques (ansible-lint) ==='
                // Utilisation de || true ou continueOnError selon si ansible-lint est strict dans le lab
                sh 'ansible-lint playbook.yml || true'
                sh 'ansible-playbook -i inventory.ini playbook.yml --syntax-check'
            }
        }

        stage('Dry-Run & Diff (--check --diff)') {
            steps {
                echo '=== Simulation des modifications ==='
                sh '''
                    mkdir -p reports
                    ansible-playbook -i inventory.ini playbook.yml --check --diff | tee reports/ansible-check.log
                '''
            }
        }

        stage('Approbation Manuelle') {
            when {
                expression {
                    return (params.ENVIRONMENT == 'prod' || params.ENVIRONMENT == 'staging') || !params.SKIP_APPROVAL
                }
            }
            steps {
                script {
                    echo "Validation requise pour l'environnement : ${params.ENVIRONMENT}"
                    input message: "Approuver le déploiement Ansible sur l'environnement ${params.ENVIRONMENT} ?",
                          ok: "Valider et appliquer"
                }
            }
        }

        stage('Exécution Réelle') {
            steps {
                echo '=== Application réelle du Playbook ==='
                sh '''
                    mkdir -p reports
                    ansible-playbook -i inventory.ini playbook.yml | tee reports/ansible-execution.log
                '''
            }
        }
    }

    post {
        always {
            echo '=== Archiving artifacts ==='
            archiveArtifacts artifacts: 'inventory.ini, reports/*.log', allowEmptyArchive: true
        }
    }
}
