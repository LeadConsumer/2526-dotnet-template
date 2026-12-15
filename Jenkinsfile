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

    stage('Deploy staging') {
        withCredentials([
            string(
                credentialsId: 'rise-db-connection',
                variable: 'DB_CONNECTION'
            )
        ]) {
            sh '''#!/bin/bash
                set -euo pipefail
                set +x

                IMAGE="rise-app:${BUILD_NUMBER}"
                ENV_FILE=$(mktemp)
                STAGING_DB_CONNECTION="${DB_CONNECTION/Host=172.16.0.10/Host=rise-postgres}"
                STAGING_DB_CONNECTION="${STAGING_DB_CONNECTION/Database=rise;/Database=rise_staging;}"

                trap 'rm -f "$ENV_FILE"' EXIT

                printf 'ConnectionStrings__DatabaseConnection=%s\\nASPNETCORE_ENVIRONMENT=Production\\nASPNETCORE_URLS=http://+:5000\\n' "$STAGING_DB_CONNECTION" > "$ENV_FILE"
                chmod 600 "$ENV_FILE"

                echo "Applying migrations and seed data to staging database."

                docker rm -f rise-staging-migrator >/dev/null 2>&1 || true
                docker run -d \
                    --name rise-staging-migrator \
                    --network rise-net \
                    --env-file "$ENV_FILE" \
                    -e ASPNETCORE_ENVIRONMENT=Development \
                    "$IMAGE"

                migrated=0
                for attempt in $(seq 1 30); do
                    if docker exec jenkins_server curl -fsS http://rise-staging-migrator:5000/ >/dev/null 2>&1; then
                        migrated=1
                        break
                    fi
                    if [ "$(docker inspect -f '{{.State.Running}}' rise-staging-migrator)" != "true" ]; then
                        break
                    fi
                    sleep 2
                done

                docker logs --tail 40 rise-staging-migrator || true
                docker rm -f rise-staging-migrator >/dev/null 2>&1 || true

                if [ "$migrated" -ne 1 ]; then
                    echo "Staging migrations or application startup failed."
                    exit 1
                fi

                echo "Staging database initialized."

                docker rm -f rise-app-staging-candidate >/dev/null 2>&1 || true

                docker run -d \
                    --name rise-app-staging-candidate \
                    --network rise-net \
                    -p 127.0.0.1:5002:5000 \
                    --env-file "$ENV_FILE" \
                    "$IMAGE"

                healthy=0
                for attempt in $(seq 1 30); do
                    if docker exec jenkins_server curl -fsS http://rise-app-staging-candidate:5000/ >/dev/null 2>&1; then
                        healthy=1
                        break
                    fi
                    sleep 2
                done

                if [ "$healthy" -ne 1 ]; then
                    docker logs --tail 80 rise-app-staging-candidate || true
                    docker rm -f rise-app-staging-candidate >/dev/null 2>&1 || true
                    echo "Staging candidate failed. Existing staging remains untouched."
                    exit 1
                fi

                if docker container inspect rise-app-staging-previous >/dev/null 2>&1; then
                    echo "Previous staging rollback container exists. Aborting."
                    docker rm -f rise-app-staging-candidate >/dev/null 2>&1 || true
                    exit 1
                fi

                had_previous=0

                if docker container inspect rise-app-staging >/dev/null 2>&1; then
                    echo "Existing staging deployment found. Preserving it for rollback."
                    docker stop rise-app-staging
                    docker rename rise-app-staging rise-app-staging-previous
                    had_previous=1
                else
                    echo "No existing staging deployment found. Performing first deployment."
                fi

                docker rm -f rise-app-staging-candidate >/dev/null

                if ! docker run -d \
                    --name rise-app-staging \
                    --restart unless-stopped \
                    --network rise-net \
                    -p 127.0.0.1:5001:5000 \
                    --env-file "$ENV_FILE" \
                    "$IMAGE"; then

                    if [ "$had_previous" -eq 1 ]; then
                        docker rename rise-app-staging-previous rise-app-staging
                        docker start rise-app-staging
                        echo "Could not start staging. Previous container restored."
                    else
                        echo "Could not start the first staging deployment."
                    fi
                    exit 1
                fi

                healthy=0
                for attempt in $(seq 1 30); do
                    if docker exec jenkins_server curl -fsS --connect-timeout 5 --max-time 10 http://rise-app-staging:5000/ >/dev/null 2>&1; then
                        healthy=1
                        break
                    fi
                    sleep 2
                done

                if [ "$healthy" -ne 1 ]; then
                    docker logs --tail 80 rise-app-staging || true
                    docker rm -f rise-app-staging >/dev/null 2>&1 || true

                    if [ "$had_previous" -eq 1 ]; then
                        docker rename rise-app-staging-previous rise-app-staging
                        docker start rise-app-staging
                        echo "Staging deployment failed. Previous staging restored."
                    else
                        echo "First staging deployment failed. No previous deployment was available."
                    fi
                    exit 1
                fi

                if [ "$had_previous" -eq 1 ]; then
                    docker rm -f rise-app-staging-previous
                fi

                echo "Staging deployment passed its HTTP readiness check."
            '''
        }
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
                    -o UserKnownHostsFile=/var/jenkins_home/.ssh/known_hosts \
                    "$SSH_TARGET" 'docker load' < "$IMAGE_ARCHIVE.gz"

                scp \
                    -i "$SSH_KEY" \
                    -o IdentitiesOnly=yes \
                    -o StrictHostKeyChecking=yes \
                    -o UserKnownHostsFile=/var/jenkins_home/.ssh/known_hosts \
                    "$ENV_FILE" "$SSH_TARGET:/home/vagrant/rise-app.env"

                ssh \
                    -i "$SSH_KEY" \
                    -o IdentitiesOnly=yes \
                    -o StrictHostKeyChecking=yes \
                    -o UserKnownHostsFile=/var/jenkins_home/.ssh/known_hosts \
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