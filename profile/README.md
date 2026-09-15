# cattomato-libs

재사용 가능한 Spring Boot 스타터 라이브러리 모음.

## 📦 Libraries

| Library | 설명 | 최신 |
|---|---|---|
| **[Alh](https://github.com/cattomato-libs/Alh)** | AOP 로깅 스타터 — traceId(MDC) · 자동 로깅 · PII 마스킹 · Slack/Discord 알림 | [![](https://img.shields.io/github/v/release/cattomato-libs/Alh?sort=semver&label=%20)](https://github.com/cattomato-libs/Alh/releases) |
| **[Oah](https://github.com/cattomato-libs/Oah)** | OAuth2 소셜로그인 스타터 — Kakao/Google · JWT · 온보딩 signup token | [![](https://img.shields.io/github/v/release/cattomato-libs/Oah?sort=semver&label=%20)](https://github.com/cattomato-libs/Oah/releases) |

## 🚀 Quick Start

JitPack 사용 시 **소비자 credential 없이** 어떤 CI/CD 환경에서도 그대로 동작합니다.

```gradle
repositories {
    mavenCentral()
    maven { url 'https://jitpack.io' }
}

dependencies {
    implementation 'com.github.cattomato-libs:Alh:1.0.0'
    implementation 'com.github.cattomato-libs:Oah:2.1.2'
}
```

각 라이브러리의 상세 사용법은 개별 README 참고.

## 📝 License

모든 라이브러리 Apache License 2.0.
