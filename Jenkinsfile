pipeline {
    agent any

    stages {
        stage ('Checkout Code') {
            steps {
                // *** IMPORTANT: Uses your new repository URL ***
                git branch: 'main', url: 'https://github.com/FezzM/lms-capstone.git'
            }
        }

        stage ('Deploy to S3') {
            steps {
                sh """
                echo 'Starting deployment to S3 bucket: lms-s3-capstone'

                # Deploys the content of the site/ folder
                aws s3 sync site/ s3://lms-s3-capstone --delete --exclude '.*'

                echo 'Deployment successful.'
                """
            }
        }
    }
}
