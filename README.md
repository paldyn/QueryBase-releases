# QueryBase

**Beta** · 1.0.0 이전 버전은 베타입니다.

macOS·Windows·Linux용 데스크톱 데이터베이스 클라이언트입니다. 이 저장소에는 소스 코드가 없고, 설치 파일과 릴리스 노트만 [Releases](https://github.com/paldyn/QueryBase-releases/releases)로 배포합니다.

[English](#english)

## 다운로드

아래 링크로 항상 최신 버전을 받을 수 있습니다.

| 플랫폼              | 파일                                                                                                              |
| ------------------- | ----------------------------------------------------------------------------------------------------------------- |
| macOS Apple silicon | [QueryBase-mac-arm64.dmg](https://github.com/paldyn/QueryBase-releases/releases/latest/download/QueryBase-mac-arm64.dmg) |
| macOS Intel         | [QueryBase-mac-x64.dmg](https://github.com/paldyn/QueryBase-releases/releases/latest/download/QueryBase-mac-x64.dmg)     |
| Windows x64         | [QueryBase-win-x64.exe](https://github.com/paldyn/QueryBase-releases/releases/latest/download/QueryBase-win-x64.exe)                 |
| Windows arm64       | [QueryBase-win-arm64.exe](https://github.com/paldyn/QueryBase-releases/releases/latest/download/QueryBase-win-arm64.exe)             |
| Linux x64 (AppImage · 자동 업데이트) | [QueryBase-linux-x86_64.AppImage](https://github.com/paldyn/QueryBase-releases/releases/latest/download/QueryBase-linux-x86_64.AppImage) |
| Linux x64 (Ubuntu · Debian `.deb`) | [QueryBase-linux-amd64.deb](https://github.com/paldyn/QueryBase-releases/releases/latest/download/QueryBase-linux-amd64.deb) |
| Linux x64 (Fedora · RHEL `.rpm`) | [QueryBase-linux-x86_64.rpm](https://github.com/paldyn/QueryBase-releases/releases/latest/download/QueryBase-linux-x86_64.rpm) |
| Linux x64 (포터블 `.tar.gz`) | [QueryBase-linux-x64.tar.gz](https://github.com/paldyn/QueryBase-releases/releases/latest/download/QueryBase-linux-x64.tar.gz) |
| Linux arm64 (AppImage · 자동 업데이트) | [QueryBase-linux-arm64.AppImage](https://github.com/paldyn/QueryBase-releases/releases/latest/download/QueryBase-linux-arm64.AppImage) |
| Linux arm64 (Ubuntu · Debian `.deb`) | [QueryBase-linux-arm64.deb](https://github.com/paldyn/QueryBase-releases/releases/latest/download/QueryBase-linux-arm64.deb) |
| Linux arm64 (Fedora · RHEL `.rpm`) | [QueryBase-linux-aarch64.rpm](https://github.com/paldyn/QueryBase-releases/releases/latest/download/QueryBase-linux-aarch64.rpm) |
| Linux arm64 (포터블 `.tar.gz`) | [QueryBase-linux-arm64.tar.gz](https://github.com/paldyn/QueryBase-releases/releases/latest/download/QueryBase-linux-arm64.tar.gz) |

이전 버전과 버전별 릴리스 노트는 [Releases](https://github.com/paldyn/QueryBase-releases/releases)에 있습니다.

- macOS: DMG를 열고 QueryBase를 응용 프로그램 폴더로 끌어다 놓거나, Homebrew로 바로 설치할 수 있습니다(`brew install --cask paldyn/tap/querybase`).
- Windows: 설치 프로그램에서 현재 사용자 또는 모든 사용자 설치와 설치 폴더를 고릅니다. 0.11.2부터 설치 파일에 코드 서명이 들어 있지만, 새 인증서라 처음 얼마 동안은 Microsoft Defender SmartScreen이 **Windows의 PC 보호** 창을 띄울 수 있습니다. 이 저장소나 paldyn.com에서 받은 파일이라면 **추가 정보 → 실행**을 눌러 설치합니다. Smart App Control을 켠 Windows 11에서는 이 선택지 없이 막힐 수 있습니다.
- Linux:
  - 한 줄 설치(권장 · 아이콘·`querybase://` 등록 및 자동 업데이트): `curl -fsSL https://paldyn.com/querybase/install.sh | sh`
  - Ubuntu / Debian: `sudo apt install ./QueryBase-linux-*.deb`
  - Fedora / RHEL / openSUSE: `sudo dnf install ./QueryBase-linux-*.rpm`
  - AppImage: 실행 권한을 주고(`chmod +x QueryBase-linux-*.AppImage`) 실행합니다. 정적 런타임을 사용해 별도 `libfuse2` 설치가 필요 없으며, FUSE를 쓸 수 없는 환경에서는 `APPIMAGE_EXTRACT_AND_RUN=1`로 실행합니다.
  - `.tar.gz`: 압축을 풀어(`tar -xzf QueryBase-linux-*.tar.gz`) `sudo` 권한 없이 바로 실행할 수 있습니다.

## 시스템 요구 사항

- macOS 13 이상(Apple silicon, Intel)
- Windows 10 이상(x64, arm64)
- Linux(x86_64, arm64 — `.deb`, `.rpm`, `.AppImage`, `.tar.gz`)
- 데이터베이스 연결에는 별도 클라이언트가 필요 없습니다(Oracle Thin 및 10g/11g 내장 JDBC 지원).

## 자동 업데이트

- 설치한 앱은 시작할 때, 그리고 실행되는 동안 마지막 확인으로부터 1시간이 지날 때마다 새 버전을 확인합니다. 잠자기에서 깨어나거나 화면 잠금이 풀리면 30초 뒤에 그때 1시간이 지났는지 보고, **도움말 → 업데이트 확인…**에서도 확인할 수 있습니다.
- 새 버전을 찾으면 묻지 않고 백그라운드에서 내려받습니다. 내려받는 동안 하단 상태 표시줄의 버전 옆에 **업데이트** 버튼이 나타나 진행 상태를 보여 주고, 준비가 끝나면 그 버튼으로 설치할 수 있습니다.
- 설치는 그 버튼이나 **다시 시작하고 설치**를 누를 때만 합니다. 다시 시작하기 전에 저장하지 않은 SQL과 커밋하지 않은 트랜잭션을 확인하며, 누르지 않으면 앱을 종료해도 설치되지 않습니다.
- 안정 버전만 받고, 이전 버전으로 되돌리지 않습니다.
- 모든 업데이트는 앱에 들어 있는 공개 키로 Ed25519 서명과 파일의 SHA-512 체크섬을 검증하고, macOS에서는 운영체제 코드 서명으로 한 번 더 검증합니다.
- github.com과 GitHub의 릴리스 다운로드 서버에만 연결하며, 고정 식별자를 보내지 않습니다. GitHub에는 IP 주소와 앱 버전이 보입니다.
- 시스템 프록시 설정을 따릅니다.

## 릴리스 노트

버전별 변경 사항은 [Releases](https://github.com/paldyn/QueryBase-releases/releases)에 있습니다.

## 버그 신고

[Issues](https://github.com/paldyn/QueryBase-releases/issues/new/choose)에서 **버그 신고** 양식을 사용해 주세요.

- 비밀번호, 연결 문자열, 호스트 이름, 키, 실제 데이터는 절대 넣지 마세요.
- 로그는 **도움말 → 로그 폴더 열기**에 있습니다. 첨부하기 전에 비밀 정보를 지우세요.

## 보안 문제 신고

보안 문제는 공개 Issue로 올리지 말고 [support@paldyn.com](mailto:support@paldyn.com)으로 보내 주세요.

## 다운로드 확인(선택)

변경할 수 없는(immutable) 릴리스로 배포하므로, [GitHub CLI](https://cli.github.com/)로 받은 파일이 이 저장소의 릴리스와 같은지 확인할 수 있습니다.

```sh
gh release verify-asset QueryBase-mac-arm64.dmg -R paldyn/QueryBase-releases
```

## 제품 약관

QueryBase는 개인 학습과 개인 프로젝트 같은 비상업적 용도로 무료로 쓸 수 있습니다. 회사·기관의 업무나 고객을 위한 일 같은 상업적 이용은 PALDYN과 별도의 상업용 라이선스 계약이 필요합니다([support@paldyn.com](mailto:support@paldyn.com)). 이 조건은 2027년 1월 4일(계약 부칙 제12항)부터 적용되며, 그 전까지는 업무 용도도 무료입니다. 설치하거나 사용하면 [최종 사용자 라이선스 계약](EULA.ko.md)([English](EULA.en.md))에 동의하는 것이며, 이 계약은 앱의 **도움말 → 이용약관…**에서도 볼 수 있습니다. 두 언어본이 다르면 한국어본이 우선합니다.

QueryBase는 독점 소프트웨어입니다. 함께 배포하는 오픈 소스 구성 요소의 고지는 앱의 **도움말 → 오픈 소스 라이선스…**에서 볼 수 있습니다.

## English

**Beta** · Versions before 1.0.0 are beta releases.

QueryBase is a desktop database client for macOS, Windows and Linux. This repository holds no source code; installers and release notes are published as [Releases](https://github.com/paldyn/QueryBase-releases/releases).

### Download

The links in the [download table](#다운로드) above always serve the newest version: `QueryBase-mac-arm64.dmg` (Apple silicon), `QueryBase-mac-x64.dmg` (Intel), `QueryBase-win-x64.exe`, `QueryBase-win-arm64.exe`, and Linux builds (`.AppImage`, `.deb`, `.rpm`, `.tar.gz` for both x64 and ARM64). Older versions and release notes are on the [Releases](https://github.com/paldyn/QueryBase-releases/releases) page.

On macOS, open the DMG and drag QueryBase to Applications, or install via Homebrew (`brew install --cask paldyn/tap/querybase`). The Windows installers have been code-signed since 0.11.2, but the certificate is new, so Microsoft Defender SmartScreen may still show **Windows protected your PC** for a while; if you downloaded the file from this repository or paldyn.com, choose **More info → Run anyway** to start the installer. With Smart App Control on, Windows 11 can block it without that choice. On Linux, run `curl -fsSL https://paldyn.com/querybase/install.sh | sh` for one-line installation (with launcher icon and auto-updates), install `.deb` (`sudo apt install ./QueryBase-linux-*.deb`) or `.rpm` (`sudo dnf install ./QueryBase-linux-*.rpm`), extract `.tar.gz`, or run the AppImage directly (`chmod +x`; `APPIMAGE_EXTRACT_AND_RUN=1` without FUSE).

### Requirements

macOS 13 or later; Windows 10 or later (x64, arm64); Linux (x86_64, arm64 — `.deb`, `.rpm`, `.AppImage`, `.tar.gz`). No separate database client is needed.

### Updates

QueryBase checks when it starts, then whenever an hour has passed since the last check while it runs, 30 seconds after the computer wakes from sleep or the screen is unlocked if an hour has passed by then, and from **Help → Check for Updates…**. It downloads a new version in the background without asking; an **Update** button in the status bar, next to the version, shows the progress and installs the update once it is ready. It installs only when you click that button or **Restart and install**, after checking unsaved SQL and open transactions; quitting does not install. It installs stable versions only and never downgrades. Each update is verified against the Ed25519 public key built into the app and its SHA-512 checksum, and on macOS also by the operating system's code signature. The app contacts only github.com and GitHub's release download servers and sends no persistent identifier (GitHub sees the IP address and app version). It follows the system proxy settings.

### Bug reports

Use the **Bug report** form in [Issues](https://github.com/paldyn/QueryBase-releases/issues/new/choose). Never include passwords, connection strings, host names, keys or real data. Logs are under **Help → Open Logs Folder**; remove secrets first.

### Security reports

Do not open public issues for security problems; email [support@paldyn.com](mailto:support@paldyn.com) instead.

### Product terms

QueryBase is free for non-commercial use, such as personal learning and personal projects. Commercial use, including work for a company or organization and work for clients, requires a separate commercial license agreement with PALDYN ([support@paldyn.com](mailto:support@paldyn.com)). These terms apply from 4 January 2027 (item 12 of the Agreement's Effective date section); until then, business use remains free. Installing or using it means accepting the [End User License Agreement](EULA.en.md), which the app also shows under **Help → License Agreement…**; if it differs from the [Korean original](EULA.ko.md), the Korean version prevails. QueryBase is proprietary software. Notices for the open source components it ships are in the app under **Help → Third-party Licenses…**.
