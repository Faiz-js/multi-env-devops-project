pipeline {
	agent any;

	tools {
		nodejs 'nodejs-24'
	}

	stages {
		stage("checkout code") {
			steps {
				echo "Pulling code from github"
				checkout scm
			}			
		}

		stage("install frontend dependencies") {
			steps {
				echo "Installing frontend dependencies"
				dir("frontend") {
					sh "npm install"	
				}
			}	
		}

		stage("install backend dependencies") {
			steps {
				echo "Installing backend dependencies"
				dir("backend") {
					sh "npm install"
				}
			}
		}

		stage("docker login") {
			steps {
				echo "Login to docker hub using credentials"
				withCredentials([
					usernamePassword(
						credentialsId: "docker-hub-credentials",
						usernameVariable: "DOCKER_HUB_USERNAME",
						passwordVariable: "DOCKER_HUB_PASSWORD"
					)
				]) {
					sh 'echo "$DOCKER_HUB_PASSWORD" | docker login -u "$DOCKER_HUB_USERNAME" --password-stdin'
				}
			}	
		}

		stage("build frontend") {
			steps {
				echo "Building frontend image"
				configFileProvider([configFile(fileId: '59c79a22-4edf-42f1-9eb4-7591236ebe78', variable: 'FRONTEND_ENV')]) {
					sh '''
						cp "$FRONTEND_ENV" ./frontend/.env.production
						docker build -t faizjs/todo-frontend:${BUILD_NUMBER} ./frontend
					'''
				}
			}
		}

		stage("build backend") {
			steps {
				echo "Building backend image"
				sh "docker build -t faizjs/todo-backend:${BUILD_NUMBER} ./backend"
			}
		}

		stage("push frontend image") {
			steps {
				echo "Pushing frontend image to docker hub"
				sh "docker push faizjs/todo-frontend:${BUILD_NUMBER}"
			}
		}

		stage("push backend image") {
			steps {
				echo "Pushing backend image to docker hub"
				sh "docker push faizjs/todo-backend:${BUILD_NUMBER}"
			}
		}

		stage("update k8s manifests") {
			steps {
				echo "updating image manifest files"
				sh """
					sed -i "s|faizjs/todo-frontend:.*|faizjs/todo-frontend:${BUILD_NUMBER}|g" k8s/deployments/frontend-deployment.yaml
					sed -i "s|faizjs/todo-backend:.*|faizjs/todo-backend:${BUILD_NUMBER}|g" k8s/deployments/backend-deployment.yaml
				"""
			}
		}

		stage("push manifest to github") {
			steps {
				echo "Pushing updated manifest to github"
				withCredentials([
					usernamePassword(
						credentialsId: "github-credentials",
						usernameVariable: "GIT_USER",
						passwordVariable: "GIT_TOKEN"
					)
				]) {
					sh """
						git config user.name "Faiz-js"
						git config user.email "faiz.momin18112003@gmail.com"
						git add k8s/deployments/frontend-deployment.yaml k8s/deployments/backend-deployment.yaml
						git commit -m "update image tags to ${BUILD_NUMBER} [skip ci]"
						git push https://${GIT_USER}:${GIT_TOKEN}@github.com/Faiz-js/multi-env-devops-project.git HEAD:production
					"""
				}
			}
		}

		stage("deploy to kubernetes") {
			steps {
				echo "Deploying to kubernetes"
				withCredentials([file(credentialsId: 'k8s-kubeconfig', variable: 'KUBECONFIG')]) {
					sh """
						kubectl cluster-info
						kubectl apply -f k8s/deployments/frontend-deployment.yaml
						kubectl apply -f k8s/deployments/backend-deployment.yaml
						kubectl rollout status deployment --timeout=180s
					"""
				}
			}
		}
	}
}
