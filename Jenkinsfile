pipeline {
    agent any

    environment {
        COMPOSE_PROJECT_NAME = "sgu"
    }

    stages {
        stage('Preparar') {
            steps {
                echo 'Limpiando contenedores e imágenes anteriores si existen...'
                bat 'docker-compose -f docker-compose.yml down --volumes --remove-orphans || exit 0'
            }
        }

        stage('Construir imágenes') {
            steps {
                echo 'Construyendo imágenes de backend y frontend...'
                bat 'docker-compose -f docker-compose.yml build'
            }
        }

        stage('Levantar servicios') {
            steps {
                echo 'Levantando todos los servicios en segundo plano...'
                bat 'docker-compose -f docker-compose.yml up -d'
            }
        }

        stage('Verificar despliegue') {
            steps {
                echo 'Verificando que los contenedores estén corriendo...'
                bat 'docker ps'
            }
        }
    }

    post {
        success {
            echo 'El pipeline se completó correctamente. Tu CRUD debería estar funcionando.'
        }
        failure {
            echo 'Algo falló en el pipeline. Revisa los logs de Jenkins.'
        }
    }
}
