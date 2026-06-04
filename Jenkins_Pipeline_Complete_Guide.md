# Jenkins Pipeline Complete Guide

## Table of Contents
1. [Jenkins Pipeline Overview](#jenkins-pipeline-overview)
2. [Pipeline Structure](#pipeline-structure)
3. [Pipeline Types](#pipeline-types)
4. [Pipeline Syntax](#pipeline-syntax)
5. [Best Practices](#best-practices)
6. [Tricky Interview Questions](#tricky-interview-questions)
7. [Scenario-Based Questions](#scenario-based-questions)

---

## Jenkins Pipeline Overview

### What is Jenkins Pipeline?
Jenkins Pipeline is a suite of plugins that supports implementing and integrating continuous delivery pipelines into Jenkins. It provides an extensible set of tools for modeling simple-to-complex delivery pipelines "as code" via the Pipeline DSL (Domain-Specific Language).

### Key Benefits
- **Code**: Pipelines are implemented in code and stored in source control
- **Durable**: Pipelines can survive both planned and unplanned restarts
- **Pausable**: Pipelines can optionally stop and wait for human input
- **Versatile**: Supports complex real-world CD requirements
- **Extensible**: Supports custom extensions to its DSL

---

## Pipeline Structure

### Basic Pipeline Structure

```groovy
pipeline {
    agent any
    
    environment {
        // Environment variables
    }
    
    stages {
        stage('Build') {
            steps {
                // Build steps
            }
        }
        
        stage('Test') {
            steps {
                // Test steps
            }
        }
        
        stage('Deploy') {
            steps {
                // Deploy steps
            }
        }
    }
    
    post {
        always {
            // Always execute
        }
        success {
            // On success
        }
        failure {
            // On failure
        }
    }
}
```

### Key Components

#### 1. **Agent**
Specifies where the pipeline or stage will execute.

```groovy
// Execute on any available agent
agent any

// Execute on specific label
agent { label 'linux' }

// Execute in Docker container
agent {
    docker {
        image 'maven:3.8.1-adoptopenjdk-11'
        args '-v /tmp:/tmp'
    }
}

// No agent (stages must define their own)
agent none
```

#### 2. **Stages**
Contains a sequence of one or more stage directives.

```groovy
stages {
    stage('Checkout') {
        steps {
            git 'https://github.com/user/repo.git'
        }
    }
    
    stage('Build') {
        steps {
            sh 'mvn clean package'
        }
    }
}
```

#### 3. **Steps**
Defines the actual work to be done.

```groovy
steps {
    echo 'Building application...'
    sh 'npm install'
    sh 'npm run build'
}
```

#### 4. **Post Actions**
Defines actions to run at the end of the pipeline or stage.

```groovy
post {
    always {
        cleanWs()
    }
    success {
        mail to: 'team@example.com',
             subject: "Build Successful: ${env.JOB_NAME}",
             body: "Build ${env.BUILD_NUMBER} succeeded"
    }
    failure {
        mail to: 'team@example.com',
             subject: "Build Failed: ${env.JOB_NAME}",
             body: "Build ${env.BUILD_NUMBER} failed"
    }
}
```

---

## Pipeline Types

### 1. Declarative Pipeline (Recommended)

**Characteristics:**
- More structured and opinionated
- Easier to read and write
- Better error checking
- Supports most common use cases

**Example:**
```groovy
pipeline {
    agent any
    
    options {
        timeout(time: 1, unit: 'HOURS')
        timestamps()
    }
    
    parameters {
        string(name: 'ENVIRONMENT', defaultValue: 'dev', description: 'Target environment')
        choice(name: 'DEPLOY_TYPE', choices: ['rolling', 'blue-green'], description: 'Deployment type')
    }
    
    stages {
        stage('Build') {
            steps {
                echo "Building for ${params.ENVIRONMENT}"
                sh 'mvn clean package'
            }
        }
        
        stage('Test') {
            parallel {
                stage('Unit Tests') {
                    steps {
                        sh 'mvn test'
                    }
                }
                stage('Integration Tests') {
                    steps {
                        sh 'mvn verify'
                    }
                }
            }
        }
        
        stage('Deploy') {
            when {
                branch 'main'
            }
            steps {
                echo "Deploying using ${params.DEPLOY_TYPE}"
                sh './deploy.sh'
            }
        }
    }
}
```

### 2. Scripted Pipeline

**Characteristics:**
- More flexible and powerful
- Uses Groovy syntax
- Better for complex logic
- Requires more expertise

**Example:**
```groovy
node {
    try {
        stage('Checkout') {
            checkout scm
        }
        
        stage('Build') {
            if (env.BRANCH_NAME == 'main') {
                sh 'mvn clean package -Pprod'
            } else {
                sh 'mvn clean package'
            }
        }
        
        stage('Test') {
            parallel(
                'Unit Tests': {
                    sh 'mvn test'
                },
                'Integration Tests': {
                    sh 'mvn verify'
                }
            )
        }
        
        stage('Deploy') {
            if (env.BRANCH_NAME == 'main') {
                input message: 'Deploy to production?', ok: 'Deploy'
                sh './deploy.sh production'
            }
        }
        
        currentBuild.result = 'SUCCESS'
    } catch (Exception e) {
        currentBuild.result = 'FAILURE'
        throw e
    } finally {
        cleanWs()
    }
}
```

---

## Pipeline Syntax

### Environment Variables

```groovy
pipeline {
    agent any
    
    environment {
        // Global environment variables
        APP_NAME = 'myapp'
        VERSION = '1.0.0'
        
        // Credentials
        AWS_CREDENTIALS = credentials('aws-creds')
        DOCKER_REGISTRY = credentials('docker-registry')
    }
    
    stages {
        stage('Build') {
            environment {
                // Stage-specific variables
                BUILD_ENV = 'production'
            }
            steps {
                echo "Building ${APP_NAME} version ${VERSION}"
                echo "AWS Access Key: ${AWS_CREDENTIALS_USR}"
            }
        }
    }
}
```

### Parameters

```groovy
pipeline {
    agent any
    
    parameters {
        string(name: 'VERSION', defaultValue: '1.0.0', description: 'Version to deploy')
        choice(name: 'ENVIRONMENT', choices: ['dev', 'staging', 'prod'], description: 'Target environment')
        booleanParam(name: 'RUN_TESTS', defaultValue: true, description: 'Run tests?')
        text(name: 'RELEASE_NOTES', defaultValue: '', description: 'Release notes')
    }
    
    stages {
        stage('Deploy') {
            steps {
                echo "Deploying version ${params.VERSION} to ${params.ENVIRONMENT}"
                script {
                    if (params.RUN_TESTS) {
                        sh 'npm test'
                    }
                }
            }
        }
    }
}
```

### Conditional Execution (When)

```groovy
pipeline {
    agent any
    
    stages {
        stage('Deploy to Dev') {
            when {
                branch 'develop'
            }
            steps {
                echo 'Deploying to dev'
            }
        }
        
        stage('Deploy to Production') {
            when {
                allOf {
                    branch 'main'
                    environment name: 'DEPLOY_PROD', value: 'true'
                }
            }
            steps {
                echo 'Deploying to production'
            }
        }
    }
}
```

---

## Best Practices

### 1. Use Declarative Pipeline
```groovy
// ✅ Good - Declarative
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }
    }
}
```

### 2. Store Pipelines in SCM (Jenkinsfile)
Store your pipeline as `Jenkinsfile` in your repository root.

### 3. Use Shared Libraries
Create reusable pipeline code across projects.

### 4. Implement Proper Error Handling
Always include try-catch blocks and post actions.

### 5. Use Credentials Securely
Never hardcode credentials - use Jenkins credentials binding.

### 6. Implement Timeouts
Prevent pipelines from running indefinitely.

### 7. Clean Workspace
Always clean up after pipeline execution.

---

## Tricky Interview Questions
