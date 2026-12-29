# cattomato-libs

재사용 가능한 Spring Boot 스타터 라이브러리 모음.

## 📦 Libraries

| Library | 설명 | 최신 |
|---|---|---|
| **[Alh](https://github.com/cattomato-libs/Alh)** | AOP 로깅 스타터 — traceId(MDC) · 자동 로깅 · JWT/비밀번호/PII 마스킹 · Slack/Discord 알림 | [![](https://img.shields.io/github/v/release/cattomato-libs/Alh?sort=semver&label=%20)](https://github.com/cattomato-libs/Alh/releases) |
| **[Oah](https://github.com/cattomato-libs/Oah)** | OAuth2 소셜로그인 스타터 — Kakao/Google · PKCE · 로그인 CSRF 방어 · JWT · 로그아웃 토큰 차단 | [![](https://img.shields.io/github/v/release/cattomato-libs/Oah?sort=semver&label=%20)](https://github.com/cattomato-libs/Oah/releases) |

## 🚀 Quick Start

JitPack 사용 시 **소비자 credential 없이** 어떤 CI/CD 환경에서도 그대로 동작합니다.

```gradle
repositories {
    mavenCentral()
    maven { url 'https://jitpack.io' }
}

dependencies {
    implementation 'com.github.cattomato-libs:Alh:2.0.1'
    implementation 'com.github.cattomato-libs:Oah:2.2.0'
}
```

둘은 독립적이라 하나만 써도 됩니다. 상세 사용법은 [Alh README](https://github.com/cattomato-libs/Alh#readme), [Oah README](https://github.com/cattomato-libs/Oah#readme) 참고.

## ⬆️ 이전 버전에서 올릴 때

- **Alh 2.0.0** — 메서드 파라미터를 기본으로 기록하지 않습니다. 필요하면 `alh.logging.log-args=true` ([가이드](https://github.com/cattomato-libs/Alh#1x-에서-올릴-때))
- **Oah 2.2.0** — 로그인 CSRF 방어는 컨트롤러에 코드 두 곳을 추가해야 적용됩니다 ([가이드](https://github.com/cattomato-libs/Oah#21x-에서-올릴-때))

## 📝 License

모든 라이브러리 Apache License 2.0.
