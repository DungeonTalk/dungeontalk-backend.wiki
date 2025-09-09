
## CI/CD 구성도

<img width="1000" height="600" alt="image" src="https://github.com/user-attachments/assets/3decae4d-e1cc-4e16-a1ae-b8c3153051bc" />

<br/>

- 안정적인 배포와 운영을 위해 Github Actions 기반의 CI/CD 파이프라인을 구축하였고, AWS 클라우드 환경에서 인프라 아키텍쳐를 설계하였습니다.

## 진행 과정

### DB와 인프라 관련 repository를 별도로 생성하여 관리

```yml
services:
  postgres:
    image: pgvector/pgvector:pg17
    ports:
      - "${POSTGRES_PORT}:5432"
    environment:
      TZ: Asia/Seoul
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: dungeondb
    volumes:
      - ./postgres/data:/var/lib/postgresql/data
      - ./postgres/init-vector.sql:/docker-entrypoint-initdb.d/init-vector.sql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER}"]
      interval: 5s
      timeout: 5s
      retries: 5

  mongo:
    image: mongo:7.0
    ports:
      - "27017:27017"
    environment:
      TZ: Asia/Seoul
      MONGO_INITDB_ROOT_USERNAME: ${MONGO_INITDB_ROOT_USERNAME}
      MONGO_INITDB_ROOT_PASSWORD: ${MONGO_INITDB_ROOT_PASSWORD}
    volumes:
      - ./mongo/data:/data/db
      - ./mongo/init.js:/docker-entrypoint-initdb.d/init.js

  valkey-session:
    image: valkey/valkey:latest
    container_name: dgt-valkey-session
    ports:
      - "${VALKEY_SESSION_PORT}:6379"
    environment:
      TZ: Asia/Seoul
    volumes:
      - ./valkey-session/data:/data
      - "${VALKEY_SESSION_CONFIG_PATH}:/etc/valkey/valkey.conf"
    command: ["valkey-server", "/etc/valkey/valkey.conf"]

  valkey-cache:
    image: valkey/valkey:latest
    container_name: dgt-valkey-cache
    ports:
      - "${VALKEY_CACHE_PORT}:6379"
    environment:
      TZ: Asia/Seoul
    volumes:
      - ./valkey-cache/data:/data
      - "${VALKEY_CACHE_CONFIG_PATH}:/etc/valkey/valkey.conf"
    command: ["valkey-server", "/etc/valkey/valkey.conf"]

  dungeontalk-ai:
    build: ../python-ai-model
    container_name: dgt-ai-service
    ports:
      - "${AI_SERVICE_PORT}:8001"
    environment:
      TZ: Asia/Seoul
      AI_SERVICE_PORT: ${AI_SERVICE_PORT}
      LLM_PROVIDER: ${LLM_PROVIDER}
      ANTHROPIC_API_KEY: ${ANTHROPIC_API_KEY}
      DEEPSEEK_API_KEY: ${DEEPSEEK_API_KEY}
      DEEPSEEK_MODEL: ${DEEPSEEK_MODEL}
      OPENAI_API_KEY: ${OPENAI_API_KEY}
      USE_REMOTE_EMBEDDINGS: ${USE_REMOTE_EMBEDDINGS}
      OPENAI_EMBEDDING_MODEL: ${OPENAI_EMBEDDING_MODEL}
      POSTGRES_HOST: postgres
      POSTGRES_PORT: ${POSTGRES_PORT}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    depends_on:
      postgres:
        condition: service_healthy
    volumes:
      - ../dungeontalk-mvp/documents:/app/documents
      - ../dungeontalk-mvp/vectorstore_openai:/app/vectorstore_openai
```

링크: https://github.com/DungeonTalk/dungeontalk-db

<br/>

### 배포 성공/실패 알림 전송

<img width="730" height="320" alt="image" src="https://github.com/user-attachments/assets/0e941dc1-8a9d-4664-8f19-73e047ed4e83" />

  * Github Actions에서 빌드, 테스트 후 Docker 이미지 생성 및 배포
  * Discord Webhook 연동으로 배포 성공/실패 알림을 팀원에게 실시간 공유

<br/>

### 실시간 모니터링

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/f37f59eb-08ed-4482-afee-7bccaa2effc2" />
<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/c19ab60c-9236-42b9-a499-d463433ddcbc" />


<br/>

* Dozzle, Netdata를 통해 로그와 서버 리소스 현황을 시각화하여 실시간 모니터링
* AWS EC2의 메모리 현황 및 각 컨테이너별 메모리 사용 현황 파악
* 장애 발생 시 빠른 원인 파악 및 대응 가능

<br/>

### AWS CI/CD 구성 작업

```
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update

sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

ubuntu@ip-172-31-34-164:~$ sudo usermod -aG docker $USER
ubuntu@ip-172-31-34-164:~$ newgrp docker
ubuntu@ip-172-31-34-164:~$ docker info
```

<br/>

### **github Actions workflow script 구성**

```yml
name: Deploy to EC2 (main, compose on EC2)

on:
  push:
    branches: ["dev"]
  workflow_dispatch: {}

concurrency:
  group: deploy-dev
  cancel-in-progress: true

jobs:
  deploy:
    runs-on: ubuntu-latest
    timeout-minutes: 30

    env:
      # EC2 내부 경로 (환경에 맞게 필요시만 수정)
      EC2_DEPLOY_DIR: /home/ubuntu/dungeontalk
      COMPOSE_FILE: docker-compose.prod.yml
      APP_SRC_DIR: /home/ubuntu/dungeontalk-backend
      PY_AI_SRC_DIR: /home/ubuntu/python-ai-model

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Start
        run: echo "Deploy to EC2 with compose managed on server"

      - name: Deploy on EC2 (build & up)
        uses: appleboy/ssh-action@v1.2.0
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ${{ secrets.EC2_USER }}
          key: ${{ secrets.EC2_SSH_KEY }}
          # port: ${{ secrets.EC2_SSH_PORT }}   # 22가 아니라면 주석 해제
          script: |
            set -euo pipefail

            echo "==> Context"
            uname -a || true
            docker compose version

            echo "==> Force pull latest code"
            if [ -d "${{ env.APP_SRC_DIR }}/.git" ]; then
              echo "Pulling app repo at ${{ env.APP_SRC_DIR }}"
              cd "${{ env.APP_SRC_DIR }}"
              git fetch origin
              git reset --hard origin/dev
              echo "Current commit: $(git rev-parse HEAD)"
            else
              echo "Skip app git pull (no .git at ${{ env.APP_SRC_DIR }})"
            fi

            if [ -d "${{ env.PY_AI_SRC_DIR }}/.git" ]; then
              echo "Pulling python-ai repo at ${{ env.PY_AI_SRC_DIR }}"
              cd "${{ env.PY_AI_SRC_DIR }}"
              git pull --rebase || true
            else
              echo "Skip python-ai git pull (no .git at ${{ env.PY_AI_SRC_DIR }})"
            fi

            echo "==> Validate compose file on EC2"
            cd "${{ env.EC2_DEPLOY_DIR }}"
            test -f "${{ env.COMPOSE_FILE }}"
            docker compose -f "${{ env.COMPOSE_FILE }}" config -q

            echo "==> Build & up (local build on EC2)"
            docker compose -f "${{ env.COMPOSE_FILE }}" up -d --build

            echo "==> Prune dangling images"
            docker image prune -f || true

            echo "==> Done"

      - name: Notify Discord (success)
        if: success()
        run: |
          content="✅ **DEV 배포 성공**\
          \n• Repo: \`${{ github.repository }}\`\
          \n• Branch: \`${{ github.ref_name }}\`\
          \n• Commit: \`${{ github.sha }}\`\
          \n• Host: \`${{ secrets.EC2_HOST }}\`"
          curl -H "Content-Type: application/json" \
               -d "$(jq -n --arg content "$content" '{content: $content}')" \
               "${{ secrets.DISCORD_WEBHOOK_URL }}"

      - name: Notify Discord (failure)
        if: failure()
        run: |
          content="❌ **DEV 배포 실패**\
          \n• Repo: \`${{ github.repository }}\`\
          \n• Branch: \`${{ github.ref_name }}\`\
          \n• Commit: \`${{ github.sha }}\`\
          \n• Host: \`${{ secrets.EC2_HOST }}\`"
          curl -H "Content-Type: application/json" \
               -d "$(jq -n --arg content "$content" '{content: $content}')" \
               "${{ secrets.DISCORD_WEBHOOK_URL }}"

```





