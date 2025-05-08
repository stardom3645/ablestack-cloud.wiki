Mold와 Slack의 메시지 형태가 다르기 때문에 Cloudstack 4.20 버전 기준으로
Mold에서 Slack에 다이렉트로 메시지를 보내는 방법은 없음.

이를 해결하기 위해 Mold와 Slack 사이에 포멧을 변경해주는 프록시 서버가 필요함.

┌────────────┐
│            │
│ CloudStack │
│   4.20     │
│            │
└────┬───────┘
     │ Webhook (POST JSON)
     ▼
┌────────────────────────────┐
│  Docker (Podman) 컨테이너  │
│  ┌──────────────────────┐ │
│  │ Flask 프록시 서버     │ │
│  │ - JSON 수신           │ │
│  │ - Slack 포맷 변환     │ │
│  └──────────────────────┘ │
└────────────┬─────────────┘
             │ POST {"text": "..."}
             ▼
       ┌────────────┐
       │   Slack    │
       │  Channel   │
       └────────────┘



# Slack Webhook 프록시 서버 구성 가이드 (Podman 기반)

## 사전 준비 사항
 - Slack Webhook URL 발급
   ```bash
   # Slack Webhook URL 예시
   https://hooks.slack.com/services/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 
   ```


## ✅ 1단계: podman 및 podman-compose 설치 확인

```bash
sudo dnf install -y podman podman-compose
```

## ✅ 2단계: 프록시 서버 프로젝트 디렉터리 구성
```bash
mkdir ~/cloudstack-slack-proxy
cd ~/cloudstack-slack-proxy
```

### 📄 app.py 생성
```bash
cat <<EOF > app.py
from flask import Flask, request
import requests
import os
import json

app = Flask(__name__)
SLACK_URL = os.getenv("SLACK_WEBHOOK")

@app.route("/webhook", methods=["POST"])
def handle_webhook():
    try:
        data = request.get_json(force=True)
        if not isinstance(data, dict):
            raise ValueError("Payload is not a JSON object")
    except Exception as e:
        print(f"JSON 파싱 실패 또는 형식 오류: {e}")
        data = {}

    print(f"수신된 데이터: {data}")

    payload = {
        "text": f"📢 CloudStack Event: {data.get('event', 'N/A')}\n💻 Name: {data.get('name', 'N/A')}\n🔗 UUID: {data.get('entityuuid', 'N/A')}"
    }

    try:
        res = requests.post(SLACK_URL, json=payload)
        print(f"Slack 응답 코드: {res.status_code}")
        print(f"Slack 응답 내용: {res.text}")
        return '', res.status_code
    except Exception as e:
        print(f"Slack 전송 중 에러: {e}")
        return 'Slack 전송 실패', 500
EOF
```


### 📄 Dockerfile 생성
```bash
cat <<EOF > Dockerfile
FROM python:3.10-slim
WORKDIR /app
COPY app.py .
RUN pip install flask requests
ENV FLASK_APP=app.py
CMD ["flask", "run", "--host=0.0.0.0", "--port=5000"]
EOF
```


### 📄 docker-compose.yml 생성
⚠️ 주의: Slack Webhook URL을 "SLACK_WEBHOOK"에 입력합니다.

```bash
cat <<EOF > docker-compose.yml
version: "3"
services:
  proxy:
    build: .
    ports:
      - "5000:5000"
    environment:
      - SLACK_WEBHOOK=https://hooks.slack.com/services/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
EOF
```

### 🔒 방화벽 허용
```bash
sudo firewall-cmd --permanent --add-port=5000/tcp
sudo firewall-cmd --reload
```

## ✅ 3단계: Podman으로 프록시 서버 실행
```bash
podman-compose up -d
```

### ▶️ 실행 확인
```bash
curl http://localhost:5000/webhook -X POST -H "Content-Type: application/json" \
     -d '{"event":"VM.CREATE","name":"test-vm","entityuuid":"abcd-1234"}'
```

## Webhook 등록
Payload URL에 "http://<Flask 설치된 VM IP 주소>:5000/webhook" 를 입력
![image](https://github.com/user-attachments/assets/797af2eb-a250-4ffd-ba57-ad3e2464b3da)
