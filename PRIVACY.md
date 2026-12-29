# Privacy Policy — Meta-Pouch

_Last updated: 2026-12-27_

## 한국어

**Meta-Pouch**는 개인·모든 기업(대기업 포함)·공공기관까지 전면 무료로 사용할 수 있으며, 로컬 우선(Offline-First)으로 동작하는 파일 압축·암호화 유틸리티입니다.

1. **개인정보 수집 없음**: Meta-Pouch는 사용자 계정, 이름, 이메일, 위치, 사용 기록, 텔레메트리, 충돌 리포트 등 어떠한 개인정보도 수집하거나 외부 서버로 전송하지 않습니다.
2. **로컬 파일 처리**: 압축, 해제, 암호화(AES-256-GCM / XChaCha20-Poly1305 / WinZip AES-256 / 7z AES-256), 무결성 검증(BLAKE3 / CRC32), 탐색기 매타피 어시스턴트 기능은 모두 사용자 PC 내부에서만 실행되며 파일 내용이 외부로 전송되지 않습니다.
3. **선택적 읽기 전용 업데이트 · 스폰서 피드**: 앱 내 모듈 설정에서 **"업데이트 · 스폰서 자동 갱신"**이 켜져 있는 경우에만 최신 버전 번호와 직접 스폰서 안내 문구를 담은 정적 HTTPS JSON(`feed/metapouch_feed.json`)을 읽기 전용으로 조회합니다. 외부 광고 SDK·추적 쿠키·식별자는 전혀 포함되지 않으며, 매타피 스폰서 안내는 **메인 Meta-Pouch 창 내부에서만** 기본 1시간 쿨다운(회당 15초 이내 자동 퇴장)으로 노출됩니다(탐색기 오버레이에서는 표시되지 않음). 해당 설정을 끄면 원격 피드 조회와 스폰서 안내 표시가 모두 중단됩니다.
4. **로컬 파일 저장**: 사용자 설정 및 광고 쿨다운 시각(`settings.json`), 피드 캐시(`feed_cache.json`), 생성된 앱/파일 아이콘(`.ico`), 사용자가 직접 실행한 선택적 로컬 AI Inbox(`inbox.json`, 기본 비활성화)만 사용자 로컬 앱 데이터 폴더에 저장됩니다.
5. **비밀번호 및 키파일 처리**: 입력된 비밀번호는 메모리에서 Argon2id 키 파생에만 사용되며 디스크에 저장되지 않고 사용 직후 `zeroize`로 덮어쓰기 됩니다.
6. **문의 (광고 · 스폰서)**: [GitHub Issues](https://github.com/jaon13/MetaPouch-Public/issues)를 통해 접수합니다.

---

## English

**Meta-Pouch** is completely free for individuals, all businesses (including large enterprises), and public institutions, designed as a local-first file compression and encryption utility.

1. **No Personal Data Collected**: Meta-Pouch does not collect, sell, or transmit any personal information, telemetry, analytics, or crash reports.
2. **Local File Processing**: All compression, extraction, encryption (AES-256-GCM / XChaCha20-Poly1305 / WinZip AES-256 / 7z AES-256), integrity verification (BLAKE3 / CRC32), and Explorer overlay assistant operations run strictly on your local device. No user files ever leave your PC.
3. **Optional Read-Only Update & Sponsor Feed**: Only when **"Auto-check updates & sponsor slot"** is enabled in Modules settings does Meta-Pouch perform a read-only HTTPS GET request for a static JSON file (`feed/metapouch_feed.json`) containing the latest app version and direct-sponsor text. It contains zero third-party ad SDKs, zero cookies, and zero tracking identifiers. Brief Metapy sponsor cards appear **only inside the main Meta-Pouch window** (never inside the Windows Explorer overlay), respect a default 1-hour cooldown (≤15 seconds per appearance), and can be dismissed instantly. Turning this setting OFF disables both remote feed requests and sponsor card display.
4. **Local Storage Only**: Only user preferences and ad cooldown timestamp (`settings.json`), cached feed metadata (`feed_cache.json`), generated app/file icons (`.ico`), and the optional user-triggered local MCP inbox (`inbox.json`, disabled by default) are stored in your local user profile directory.
5. **Passwords & Keyfiles**: Passphrases are used strictly in memory for Argon2id key derivation, never persisted to disk, and cleared via `zeroize` immediately after use.
6. **Contact (Sponsorships & Feedback)**: For direct sponsorship inquiries or feedback, please visit [GitHub Issues](https://github.com/jaon13/MetaPouch-Public/issues).
