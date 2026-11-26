pipeline {
    agent any
    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
    }
    stages {
        stage('Checkout GitHub') {
            steps { checkout scm }
        }
        stage('Check Python') {
            steps {
                bat '''
                    @echo off
                    where python
                    python --version
                    python -c "import sys; assert sys.version_info[:2] == (3, 12), sys.version"
                '''
            }
        }
        stage('Setup Environment') {
            steps { bat 'python -m venv .venv' }
        }
        stage('Install Dependencies') {
            steps {
                bat '.venv\\Scripts\\python.exe -m pip install -r requirements.txt'
            }
        }
        stage('Code Validation') {
            steps { bat '.venv\\Scripts\\python.exe -m py_compile app.py' }
        }
        stage('Dependency Testing') {
            steps { bat '.venv\\Scripts\\python.exe -m pip check' }
        }
        stage('Import Testing') {
            steps {
                bat '''.venv\\Scripts\\python.exe -c "import streamlit, faiss, fitz, numpy, requests, docx, sentence_transformers; print('All imports successful')"'''
            }
        }
        stage('Build Application') {
            steps {
                archiveArtifacts artifacts: 'app.py, requirements.txt, README.md, Jenkinsfile', fingerprint: true
            }
        }
    }
    post {
        success { echo 'NLP CI build successful' }
        failure { echo 'Build failed. Check Console Output.' }
    }
}
