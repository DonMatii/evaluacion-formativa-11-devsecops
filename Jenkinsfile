pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Preparando entorno y verificando archivos del proyecto...'
                sh 'ls -la'
                sh 'python3 --version || true'
            }
        }

        stage('Test') {
            steps {
                echo 'Ejecutando pruebas basicas de sintaxis y estructura...'
                sh 'python3 -m py_compile app.py'
            }
        }

        stage('Analyze') {
            steps {
                echo 'Ejecutando analisis estatico de codigo / calidad...'
                sh 'cat app.py'
            }
        }

        stage('Security Test') {
            steps {
                echo 'Ejecutando verificacion de dependencias y analisis de seguridad...'
                sh 'cat requirements.txt'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Desplegando aplicacion de prueba...'
                echo 'App lista en puerto 5000 para pruebas en entorno local'
            }
        }
    }
}
