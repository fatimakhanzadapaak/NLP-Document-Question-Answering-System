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
        stage('Deploy Locally') {
            steps {
                powershell '''
                    $ErrorActionPreference = 'Stop'
                    $deploy = Join-Path $env:LOCALAPPDATA 'NLP-QA-Deployment'
                    New-Item -ItemType Directory -Force -Path $deploy | Out-Null
                    $pidFile = Join-Path $deploy 'streamlit.pid'
                    if (Test-Path $pidFile) {
                        $oldId = [int](Get-Content $pidFile)
                        $old = Get-CimInstance Win32_Process -Filter "ProcessId=$oldId"
                        if ($old -and $old.CommandLine -like '*NLP-QA-Deployment*' -and $old.CommandLine -like '*streamlit*') {
                            Stop-Process -Id $oldId -Force
                            Wait-Process -Id $oldId -Timeout 15 -ErrorAction SilentlyContinue
                        }
                        Remove-Item $pidFile -Force
                    }
                    if (Get-NetTCPConnection -LocalPort 8502 -State Listen -ErrorAction SilentlyContinue) {
                        throw 'Port 8502 is occupied.'
                    }
                    Copy-Item app.py, requirements.txt -Destination $deploy -Force
                    $python = Join-Path $deploy '.venv\\Scripts\\python.exe'
                    if (!(Test-Path $python)) {
                        python -m venv (Join-Path $deploy '.venv')
                        if ($LASTEXITCODE -ne 0) { throw 'Deployment venv creation failed' }
                    }
                    & $python -m pip install -r (Join-Path $deploy 'requirements.txt')
                    if ($LASTEXITCODE -ne 0) { throw 'Deployment dependency installation failed' }
                    $env:JENKINS_NODE_COOKIE = 'nlp-qa-deployment'
                    $app = Join-Path $deploy 'app.py'
                    $process = Start-Process -FilePath $python -ArgumentList @('-m','streamlit','run',('"' + $app + '"'),'--server.address','127.0.0.1','--server.port','8502','--server.headless','true') -WorkingDirectory $deploy -RedirectStandardOutput (Join-Path $deploy 'streamlit.out.log') -RedirectStandardError (Join-Path $deploy 'streamlit.err.log') -PassThru
                    Set-Content -Path $pidFile -Value $process.Id
                    $healthy = $false
                    for ($i = 0; $i -lt 60; $i++) {
                        try {
                            $response = Invoke-WebRequest -UseBasicParsing 'http://127.0.0.1:8502/_stcore/health' -TimeoutSec 3
                            if ($response.StatusCode -eq 200) { $healthy = $true; break }
                        } catch {}
                        Start-Sleep -Seconds 2
                    }
                    if (!$healthy) {
                        if (!$process.HasExited) { Stop-Process -Id $process.Id -Force }
                        throw 'Streamlit health check failed; inspect deployment logs.'
                    }
                    Write-Host 'Deployment healthy: http://localhost:8502'
                '''
            }
        }
    }
    post {
        success { echo 'NLP CI/CD build and deployment successful' }
        failure { echo 'Build failed. Check Console Output.' }
    }
}
