<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
    <img alt="ttukttakttukttak banner" src="./assets/banner-dark.svg" width="100%" />
  </picture>
</div>

<p align="center">
  불편한 건 직접 가볍게 뚝딱 만들어 씁니다.<br />
  <sub>Building lightweight self-hosted apps, practical system patches, and custom firmware.</sub>
</p>

---

### Featured Projects

#### Self-Hosting

| Project | Stack | Description |
| :--- | :--- | :--- |
| **[go-nvr](https://github.com/ttukttakttukttak/go-nvr)** | `Go` `FFmpeg` `Docker` | 외부 Go 의존성 0개, 30~60MB RAM 초경량 다중 CCTV NVR (ONVIF/RTSP/PTZ) |
| **[owntrack-lite](https://github.com/ttukttakttukttak/owntrack-lite)** | `Go` `SQLite` `React` `Docker` | Dawarich 대체 초경량 OwnTracks 위치·Wi-Fi 트래커 & RFC 3161 공인 타임스탬프 증빙 |
| **[Honbako](https://github.com/ttukttakttukttak/Honbako)** | `Go` `SQLite` `Docker` | 경량 셀프호스팅 만화 뷰어 · 다운로더 · ZIP 이동기 · LANraragi/OPDS 1.2 통합 서버 |

#### Windows & Embedded

| Project | Stack | Description |
| :--- | :--- | :--- |
| **[vprinter](https://github.com/ttukttakttukttak/vprinter)** | `Go` `Ghostscript` `Docker` | 모두의프린터 대체 실제 프린터 드라이버 기반 소프트웨어 IP 프린터 & PDF·JPG·PNG 변환기 |
| **[L2TPGuard](https://github.com/ttukttakttukttak/L2TPGuard)** | `Go` `WebView2` `Win32` | WireGuard `AllowedIPs` 스타일 Windows 네이티브 L2TP/IPsec 분할 터널링 클라이언트 |
| **[smalltv-ultra-kr-desk](https://github.com/ttukttakttukttak/smalltv-ultra-kr-desk)** | `C++` `ESP8266` `OTA` | SmallTV-Ultra 한국어 시계 · 기상청 날씨 · NAS 실시간 모니터 Wi-Fi OTA 펌웨어 |

#### Patches & Custom Builds

| Project | Stack | Description |
| :--- | :--- | :--- |
| **[hwp-patch](https://github.com/ttukttakttukttak/hwp-patch)** | `Python` `Win32` | 한글(HWP) 2022/2024 PDF 사진 고화질 유지 + HWP→HWPX 강제 저장 해제 통합 패치 |
| **[kavita-custom](https://github.com/ttukttakttukttak/kavita-custom)** | `C#` `CSS` `Docker` | Kavita `v0.9.2` 비대표 회차 커버 생성 생략 패치 · 리스트 뷰 커스텀 Docker 빌드 |
| **[mihon-dual](https://github.com/ttukttakttukttak/mihon-dual)** | `Kotlin` `Android` | Mihon 안드로이드 리더 페이지 뷰어 양면(듀얼 페이지) 보기 기능 추가 커스텀 포크 |
| **[ytm-wireguard-patches](https://github.com/ttukttakttukttak/ytm-wireguard-patches)** | `Kotlin` `Go` `Morphe` | YouTube Music 내장 유저스페이스 WireGuard 프록시(`VpnService` 미사용) & 백그라운드 재생 유지 패치 |
| **[instagram-reels2x-patches](https://github.com/ttukttakttukttak/instagram-reels2x-patches)** | `Kotlin` `Java` `Morphe` | Instagram 릴스 2배속 고정 커스텀 Morphe/Piko 패치 |

---

### What I Focus On

- **Zero-Bloat Self-Hosting** — 저사양 NAS에서 수십 MB 메모리로 돌아가는 단일 정적 바이너리 (`Go` + `SQLite`)
- **System & App Patches** — 바이너리·소스·Morphe 패치로 기존 소프트웨어의 불편을 최소 수정으로 해결
- **Hardware & Firmware** — 분해 없이 Wi-Fi OTA로 올리는 한국어 커스텀 임베디드 펌웨어

---

### Built With

<p>
  <img alt="Go" src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" />
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" />
  <img alt="C++" src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" />
  <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" />
</p>
