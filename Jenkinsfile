node {
    stage('Preparation') {
        checkout scm
    }

    stage('Build and Test') {
        sh '''
            docker run --rm \
                --volumes-from jenkins_server \
                -w "$WORKSPACE" \
                mcr.microsoft.com/dotnet/sdk:9.0 \
                sh -c 'dotnet restore Rise.sln && dotnet build Rise.sln --configuration Release --no-restore && dotnet test Rise.sln --configuration Release --no-build'
        '''
    }

    stage('Docker Build') {
        sh 'docker build -t rise-app:${BUILD_NUMBER} .'
    }

    stage('Transfer image and deploy production') {
        withCredentials([
            string(
                credentialsId: 'rise-db-connection',
                variable: 'DB_CONNECTION'
            )
        ]) {
            sh '''
                set -eu
                set +x

                SSH_KEY=/var/jenkins_home/.ssh/id_ed25519
                SSH_TARGET=vagrant@192.0.2.10

                ENV_FILE=$(mktemp)
                IMAGE_ARCHIVE=$(mktemp)
                trap 'rm -f "$ENV_FILE" "$IMAGE_ARCHIVE" "$IMAGE_ARCHIVE.gz"' EXIT

                printf 'ConnectionStrings__DatabaseConnection=%s\\nASPNETCORE_ENVIRONMENT=Production\\nASPNETCORE_URLS=http://+:5000\\n' "$DB_CONNECTION" > "$ENV_FILE"
                chmod 600 "$ENV_FILE"

                docker save -o "$IMAGE_ARCHIVE" "rise-app:${BUILD_NUMBER}"
                gzip -1 "$IMAGE_ARCHIVE"

                ssh \
                    -i "$SSH_KEY" \
                    -o IdentitiesOnly=yes \
                    -o StrictHostKeyChecking=yes \
                    "$SSH_TARGET" 'docker load' < "$IMAGE_ARCHIVE.gz"

                scp \
                    -i "$SSH_KEY" \
                    -o IdentitiesOnly=yes \
                    -o StrictHostKeyChecking=yes \
                    "$ENV_FILE" "$SSH_TARGET:/home/vagrant/rise-app.env"

                ssh \
                    -i "$SSH_KEY" \
                    -o IdentitiesOnly=yes \
                    -o StrictHostKeyChecking=yes \
                    "$SSH_TARGET" "IMAGE=rise-app:${BUILD_NUMBER} bash -s" <<'REMOTE'
                set -euo pipefail

                ENV_FILE=/home/vagrant/rise-app.env
                chmod 600 "$ENV_FILE"

                docker rm -f rise-app-candidate >/dev/null 2>&1 || true

                docker run -d \
                    --name rise-app-candidate \
                    --restart unless-stopped \
                    --network mgmt_net \
                    -p 127.0.0.1:5001:5000 \
                    --env-file "$ENV_FILE" \
                    "$IMAGE"

                healthy=0
                for attempt in $(seq 1 30); do
                    if curl -fsS http://127.0.0.1:5001/ >/dev/null; then
                        healthy=1
                        break
                    fi
                    sleep 2
                done

                if [ "$healthy" -ne 1 ]; then
                    echo "Candidate failed its HTTP readiness check."
                    docker logs --tail 80 rise-app-candidate || true
                    docker rm -f rise-app-candidate >/dev/null 2>&1 || true
                    rm -f "$ENV_FILE"
                    exit 1
                fi

                echo "Candidate passed its HTTP readiness check."

                if docker container inspect rise-app-previous >/dev/null 2>&1; then
                    echo "A previous rollback container already exists. Aborting promotion."
                    docker rm -f rise-app-candidate >/dev/null 2>&1 || true
                    rm -f "$ENV_FILE"
                    exit 1
                fi

                had_previous=0
                if docker container inspect rise-app >/dev/null 2>&1; then
                    docker stop rise-app
                    docker rename rise-app rise-app-previous
                    had_previous=1
                fi

                docker run -d \
                    --name rise-app \
                    --restart unless-stopped \
                    --network mgmt_net \
                    -p 127.0.0.1:5000:5000 \
                    --env-file "$ENV_FILE" \
                    "$IMAGE"

                healthy=0
                for attempt in $(seq 1 30); do
                    if curl -fsS http://127.0.0.1:5000/ >/dev/null; then
                        healthy=1
                        break
                    fi
                    sleep 2
                done

                if [ "$healthy" -ne 1 ]; then
                    echo "Production deployment failed. Restoring previous container."
                    docker logs --tail 80 rise-app || true
                    docker rm -f rise-app >/dev/null 2>&1 || true

                    if [ "$had_previous" -eq 1 ]; then
                        docker rename rise-app-previous rise-app
                        docker start rise-app
                    fi

                    docker rm -f rise-app-candidate >/dev/null 2>&1 || true
                    rm -f "$ENV_FILE"
                    exit 1
                fi

                if [ "$had_previous" -eq 1 ]; then
                    docker rm -f rise-app-previous
                fi

                docker rm -f rise-app-candidate >/dev/null
                rm -f "$ENV_FILE"

                echo "Production deployment passed its HTTP readiness check."
                docker ps --filter name=rise-app
                REMOTE
            '''.stripIndent()
        }
    }
}