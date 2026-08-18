pipeline {
    agent any

    // Partie C : Retention des builds et Timeout global (15 minutes max)
    options {
        buildDiscarder(logRotator(numToKeepStr: '10', artifactNumToKeepStr: '5'))
        timeout(time: 15, unit: 'MINUTES')
        disableConcurrentBuilds()
    }

    // Partie B : Paramètres configurables
    parameters {
        choice(
            name: 'ENVIRONMENT', 
            choices: ['dev', 'test', 'prod'], 
            description: 'Environnement de destination cible'
        )
        string(
            name: 'VERSION', 
            defaultValue: '1.0.0', 
            description: 'Numéro de version de l\'artefact (ex: 1.0.0)'
        )
        booleanParam(
            name: 'DRY_RUN', 
            defaultValue: true, 
            description: 'Si coché, simule l\'exécution sans appliquer les modifications'
        )
        string(
            name: 'CHANGE_REFERENCE', 
            defaultValue: 'TICKET-000', 
            description: 'Référence du ticket JIRA ou de la demande de changement'
        )
    }

    stages {
        stage('Préparation & Informations Git') {
            steps {
                script {
                    // Extraction du commit hash court (Partie A)
                    def gitCommit = sh(script: 'git rev-parse --short HEAD || echo "no-git"', returnStdout: true).trim()
                    
                    // Partie A : Nom de build explicite (#BUILD - HASH)
                    currentBuild.displayName = "#${BUILD_NUMBER}-${gitCommit}"
                    
                    echo "=============================================="
                    echo "Début du build : ${currentBuild.displayName}"
                    echo "Ticket / Ref  : ${params.CHANGE_REFERENCE}"
                    echo "=============================================="
                }
            }
        }

        stage('Validation des Paramètres') {
            steps {
                script {
                    // Partie B : Refus strict si l'environnement est invalide
                    def allowedEnvs = ['dev', 'test', 'prod']
                    if (!allowedEnvs.contains(params.ENVIRONMENT)) {
                        error "ERREUR : L'environnement '${params.ENVIRONMENT}' est invalide. Valeurs autorisées : ${allowedEnvs}"
                    }

                    // Validation du format de version (chiffres.chiffres.chiffres)
                    if (!(params.VERSION =~ /^[0-9]+\.[0-9]+\.[0-9]+$/)) {
                        echo "AVERTISSEMENT : Le format de version '${params.VERSION}' ne respecte pas le schéma SemVer (ex: 1.0.0)."
                    }

                    echo "Validation réussie pour l'environnement : ${params.ENVIRONMENT}"
                }
            }
        }

        stage('Exécution & Génération d\'Artefact') {
            steps {
                sh '''
                    echo "=== Contexte d'exécution ==="
                    echo "Environnement  : ${ENVIRONMENT}"
                    echo "Version        : ${VERSION}"
                    echo "Mode Dry-Run   : ${DRY_RUN}"
                    echo "Réf. Changement: ${CHANGE_REFERENCE}"
                    
                    if [ "${DRY_RUN}" = "true" ]; then
                        echo "[DRY-RUN] Simulation de l'exécution (aucune modification appliquée)."
                    else
                        echo "[DEPLOY] Déploiement effectif en cours..."
                    fi

                    # Partie A : Génération de l'artefact
                    mkdir -p artifacts
                    COMMIT_HASH=$(git rev-parse --short HEAD 2>/dev/null || echo "N/A")
                    printf 'build=%s\ncommit=%s\nenvironment=%s\nversion=%s\n' "$BUILD_NUMBER" "$COMMIT_HASH" "$ENVIRONMENT" "$VERSION" > artifacts/build-info.txt
                '''
            }
        }

        stage('Post-traitement & Archivage') {
            steps {
                echo "Archivage des artefacts de build..."
                // Archivage de l'artefact texte produit (Partie A)
                archiveArtifacts artifacts: 'artifacts/build-info.txt', fingerprint: true
            }
        }
    }

    // Partie C : Section POST
    post {
        always {
            echo "Nettoyage ou tâches systématiques de fin de pipeline..."
        }
        success {
            echo "Le build ${currentBuild.displayName} s'est terminé avec SUCCÈS sur l'environnement ${params.ENVIRONMENT} !"
        }
        failure {
            echo "ÉCHEC du build ${currentBuild.displayName}. Veuillez vérifier les logs ci-dessus."
        }
    }
}
