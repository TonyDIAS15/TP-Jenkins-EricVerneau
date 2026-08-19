pipeline {
    agent {
        label 'aws-lab'
    }

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    stages {
        stage('Validation de la syntaxe') {
            steps {
                script {
                    echo "=== Vérification de la syntaxe du Playbook ==="
                    // Si ansible-lint est présent on l'utilise, sinon fallback sur la vérification standard ansible
                    sh '''
                        if command -v ansible-lint >/dev/null 2>&1; then
                            ansible-lint playbook.yml > lint-report.txt || true
                        else
                            echo "ansible-lint non installé, fallback sur ansible-playbook --syntax-check" > lint-report.txt
                            ansible-playbook -i inventory.ini playbook.yml --syntax-check >> lint-report.txt
                        fi
                        cat lint-report.txt
                    '''
                }
            }
        }

        stage('Simulation & Contrôle (--check --diff)') {
            steps {
                withCredentials([sshUserPrivateKey(credentialsId: 'aws-ec2-ssh-key', keyFileVariable: 'SSH_KEY', usernameVariable: 'SSH_USER')]) {
                    script {
                        echo "=== Dry-run Ansible (--check --diff) ==="
                        sh '''
                            ansible-playbook -i inventory.ini playbook.yml \
                            --check --diff \
                            -u ${SSH_USER:-ubuntu} \
                            --private-key "$SSH_KEY" \
                            --ssh-common-args='-o StrictHostKeyChecking=no' > dry-run-report.txt
                        
                            cat dry-run-report.txt
                        '''
                    }
                }
            }
        }

        stage('Approbation Manuelle') {
            steps {
                script {
                    echo "En attente de confirmation..."
                    input message: "Validez-vous l'exécution du playbook Ansible sur l'environnement web_lab ?", 
                          ok: "Approuver et Déployer"
                }
            }
        }

        stage('Exécution réelle') {
            steps {
                withCredentials([sshUserPrivateKey(credentialsId: 'aws-ec2-ssh-key', keyFileVariable: 'SSH_KEY', usernameVariable: 'SSH_USER')]) {
                    script {
                        echo "=== Application réelle des modifications Ansible ==="
                        sh '''
                            ansible-playbook -i inventory.ini playbook.yml \
                            -u ${SSH_USER:-ubuntu} \
                            --private-key "$SSH_KEY" \
                            --ssh-common-args='-o StrictHostKeyChecking=no' | tee execution-report.txt
                        '''
                    }
                }
            }
        }
    }

    post {
        always {
            echo "=== Archivage des rapports d'exécution ==="
            archiveArtifacts artifacts: '*.txt', allowEmptyArchive: true
        }
        success {
            echo "Pipeline TP5 exécuté avec succès !"
        }
        failure {
            echo "Échec du pipeline Ansible."
        }
    }
}
