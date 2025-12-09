pipeline {
    agent any
    stages {
        stage('Descargar Código') {
            steps {
                // Jenkins clona automáticamente el repo, pero imprimimos mensaje
                echo 'Código descargado de GitHub...'
                sh 'ls -la' // Listar archivos para ver que estamos en el repo
            }
        }
        stage('Testear') {
            steps {
                echo 'Corriendo tests sobre el repositorio...'
            }
        }
        stage('Desplegar') {
            steps {
                echo 'Simulando despliegue...'
            }
        }
    }
}
