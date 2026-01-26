# T:CURITY

<p align="center">
  <img src="https://tcurity.com/logo.svg" alt="T:CURITY Logo" width="200">
</p>

<p align="center">
  <strong>봇은 막고, 사람은 통과</strong><br>
  AI 기반 2-Phase CAPTCHA 보안 솔루션
</p>

<p align="center">
  <a href="https://tcurity.com">🌐 Website</a> •
  <a href="https://tcurity.com/ticket-demo-site/">🎫 Demo</a>
</p>

---

## 🛡️ T:CURITY란?

T:CURITY는 행동 패턴 분석과 이미지 인식을 결합한 **2-Phase CAPTCHA** 솔루션입니다.

티켓 예매, 한정판 구매 등 **오픈런 환경**에서 매크로와 봇을 효과적으로 차단하면서, 실제 사용자에게는 빠르고 간편한 인증 경험을 제공합니다.

### ✨ 주요 특징

| 기능 | 설명 |
|------|------|
| **2-Phase 검증** | 드래그 분석(Phase A) + 이미지 선택(Phase B) |
| **AI 봇 탐지** | Isolation Forest, Random Forest 기반 행동 분석 |
| **99.7% 탐지율** | 높은 정확도의 봇 차단 |
| **< 2초 인증** | 빠른 사용자 경험 |
| **S2S 검증** | 서버 간 통신으로 프론트엔드 비신뢰 구조 |

---

## 🏗️ 시스템 아키텍처

```
┌─────────────────────────────────────────────────────────────┐
│                        Client                               │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐      │
│  │   Landing   │    │  Demo Site  │    │  고객사 사이트 │      │
│  └──────┬──────┘    └──────┬──────┘    └──────┬──────┘      │
│         │                  │                  │             │
│         └──────────────────┼──────────────────┘             │
│                            ▼                                │
│                   ┌─────────────┐                           │
│                   │ CAPTCHA SDK │                           │
│                   └──────┬──────┘                           │
└──────────────────────────┼──────────────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────────────┐
│                     Main Server                              │
│  ┌─────────┐    ┌─────────┐    ┌─────────┐                   │
│  │  Nginx  │───▶│ Backend │───▶│  Redis  │                   │
│  └─────────┘    └────┬────┘    └─────────┘                   │
│                      │                                       │
└──────────────────────┼───────────────────────────────────────┘
                       │ Internal Network
                       ▼
┌──────────────────────────────────────────────────────────────┐
│                      GPU Server                              │
│                   ┌───────────┐                              │
│                   │ AI Server │                              │
│                   └───────────┘                              │
└──────────────────────────────────────────────────────────────┘
```

---

## 📦 Repositories

| Repository | 설명 | 기술 스택 |
|------------|------|-----------|
| [**landing**](https://github.com/t-curity/landing) | 서비스 랜딩 페이지 | React, Vite |
| [**captcha-sdk**](https://github.com/t-curity/captcha-sdk) | 클라이언트 SDK | TypeScript, Vite |
| [**tcurity-backend**](https://github.com/t-curity/tcurity-backend) | API 서버 | FastAPI, Redis |
| [**tcurity-ai**](https://github.com/t-curity/tcurity-ai) | AI 추론 서버 | FastAPI, scikit-learn |
| [**ticket-site-demo**](https://github.com/t-curity/ticket-site-demo) | 예매 데모 사이트 | React, Vite, Tailwind |
| [**infra-deploy**](https://github.com/t-curity/infra-deploy) | 인프라 & CI/CD | Docker, GitHub Actions |

---

## 🚀 Quick Start

### SDK 설치

```html
<script src="https://tcurity.com/sdk.js"></script>
```

### CAPTCHA 실행

```javascript
const sessionId = await TCuritySDK.captcha("YOUR_CLIENT_ID");
// sessionId를 서버로 전달하여 S2S 검증
```

### 서버 검증 (S2S)

```python
response = requests.post(
    "https://tcurity.com/api/v1/session/verify",
    headers={
        "X-Client-Id": "YOUR_CLIENT_ID",
        "X-Client-Secret-Key": "YOUR_SECRET_KEY"
    },
    json={"session_id": session_id}
)
```

---

## 💰 가격 정책

| 플랜 | 요청 | 동시 접속 | 가격 |
|------|------|----------|------|
| **Starter** | 10,000/월 | 50명 | 무료 |
| **Growth** | 100,000/월 | 500명 | ₩39,000/월 |
| **Business** | 500,000/월 | 2,000명 | ₩149,000/월 |
| **Enterprise** | 무제한 | 무제한 | 문의 |

---

## 📞 Contact

- **Website**: https://tcurity.com
- **Email**: support@tcurity.com

---

## 📄 License

MIT License - Copyright (c) 2025 T:CURITY
