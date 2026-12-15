pipeline {
    agent any

    stages {
		stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Thang0012018/simple-java-maven-app.git'
            }
        }
            post {
				success { echo 'Build thành công' }
				failure { echo 'Build thất bại' }
                }
            }
        }
    }
}
