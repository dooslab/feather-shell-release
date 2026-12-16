<p align="center"><img src="images/icon.png" width="96" alt="Feather Shell 아이콘"></p>
<h1 align="center">Feather Shell</h1>
<p align="center">서버 목록, 터미널, 파일 관리, 서버 상태를 한 창에서 쓰는 Windows용 SSH 클라이언트</p>
<p align="center"><a href="https://github.com/dooslab/feather-shell-release/releases/latest"><b>내려받기</b></a> · <a href="#설치">설치</a> · <a href="#english">English</a></p>

![Feather Shell 터미널과 파일 목록](images/terminal.png)

## 주요 기능

**P** 표시는 Plus 기능입니다.

- **연결 관리**: SFTP(SSH) · FTP · FTPS 연결을 그룹으로 정리, 개인 키, 서버 키 지문 확인. 저장한 비밀번호는 Windows 자격 증명 관리자에 보관합니다
- **터미널**: 서버 SSH와 로컬 셸(PowerShell · Git Bash · 명령 프롬프트 · WSL), 트루컬러, 한글 입력, 자주 쓰는 빠른 명령
- **폴더 이동**: `ls` 목록의 폴더를 `Ctrl+클릭`해 이동, 파일 목록이 터미널의 현재 폴더를 따라가고, 자주 가는 폴더는 즐겨찾기로
- **파일 관리**: 끌어 놓아 올리기, 폴더째 내려받기, 이름 바꾸기 · 이동 · 복제 · 권한 · 삭제
- **서버 파일 편집 P**: 탭에서 고치고 `Ctrl+S`로 업로드, 로컬과 비교 · 병합 · 동기화, 서버에서 찾기
- **서버 상태**: CPU · 메모리 · 스왑 · 네트워크. 디스크 · 프로세스와 기준 초과 알림은 **P**
- **포트 포워딩 P**, **여러 서버에 같은 명령 보내기 P**
- **터미널 AI P**: 오류 설명과 명령 만들기. 내 API 키나 로컬 모델을 사용합니다
- 로컬 파일 편집, Markdown · JSON · CSV · Excel 미리보기, 로그 따라가기
- 테마 4가지, 한국어 · English · 日本語 · 简体中文

## Free와 Plus

| | Free | Plus |
|---|:---:|:---:|
| SSH · 로컬 터미널 | ✓ | ✓ |
| 서버 파일 올리기 · 내려받기 · 보기 | ✓ | ✓ |
| 동시에 연결하는 서버 | 2개 | 제한 없음 |
| 빠른 명령 | 3개 | 제한 없음 |
| 서버 상태 | 요약 | 디스크 · 프로세스 · 알림 포함 |
| 서버 파일 고쳐서 저장 | | ✓ |
| 서버에서 찾기, 비교 · 동기화, 하위 폴더까지 권한 | | ✓ |
| 서버 로그 필터 | | ✓ |
| 포트 포워딩, 여러 서버에 같은 명령 | | ✓ |
| 터미널 AI | | ✓ |

처음 실행한 날부터 30일 동안 키 없이 Plus를 모두 체험할 수 있습니다. 체험이 끝나면 Plus 기능만 잠기고 나머지는 계속 무료입니다. Free는 회사 업무에도 사용할 수 있습니다. [Feather Code](https://github.com/dooslab/feather-code-release) Plus 키로도 Shell Plus를 사용할 수 있습니다.

## 설치

1. [최신 릴리스](https://github.com/dooslab/feather-shell-release/releases/latest)에서 `FeatherShell-x.y.z-setup.exe`를 내려받습니다.
2. 실행해 안내대로 설치합니다. 관리자 권한 없이 현재 사용자용으로 설치할 수 있습니다.

- **지원 환경**: Windows 10 이상, 64비트 (x64)
- **SmartScreen 경고**: 아직 코드 서명을 하지 않아 "Windows의 PC 보호" 창이 뜰 수 있습니다. 이 저장소에서 받은 파일이 맞는지 아래 방법으로 확인한 뒤 **추가 정보 › 실행**을 누르세요.

### 파일 확인 (SHA-256)

PowerShell에서 나온 값이 릴리스에 함께 있는 `.sha256` 파일의 값과 같으면 됩니다.

```powershell
Get-FileHash .\FeatherShell-x.y.z-setup.exe -Algorithm SHA256
```

## 업데이트

앱을 시작할 때 하루 한 번 새 버전을 확인하고, 있으면 알려 줍니다. 내려받은 파일은 SHA-256을 확인한 뒤 설치합니다. 자동 확인은 설정에서 끌 수 있습니다.

## 개인 정보

- 설정은 내 PC의 `%APPDATA%\Feather Shell\data`에 저장됩니다.
- 오류 보고는 동의했을 때만 보냅니다.

## 문의

버그와 제안은 [Issues](https://github.com/dooslab/feather-shell-release/issues)에 남겨 주세요. 누구나 볼 수 있는 곳이니 비밀번호, 서버 주소, 라이선스 키는 적지 마세요.

## 이 저장소에 대해

설치 파일을 배포하는 저장소이며 **프로그램 소스 코드는 들어 있지 않습니다.** GitHub가 자동으로 붙이는 `Source code (zip)`, `Source code (tar.gz)`에는 이 안내 문서와 그림만 있습니다. 설치하려면 `setup.exe`를 받으세요.

## Feather 시리즈

| 앱 | 용도 |
|---|---|
| [Feather Code](https://github.com/dooslab/feather-code-release) | 편집기에 Git, 서버, 터미널, 데이터베이스까지 |
| **Feather Shell** (이 앱) | SSH 터미널과 서버 파일 관리 |
| [Feather Note](https://github.com/dooslab/feather-note-release) | 가벼운 텍스트 · 코드 편집기 (무료) |

## 라이선스

Copyright (c) 2026 DOOSOLUTION(두오솔루션). All rights reserved.

오픈소스가 아닙니다. Free는 개인과 회사 모두 무료로 사용할 수 있고, Plus는 유료 라이선스 키가 필요합니다. 수정본 배포와 판매는 허용되지 않습니다. 전체 조건은 설치할 때 표시됩니다.

---

## English

**Feather Shell** is a lightweight SSH client for Windows: server list, terminal, file manager and server status in one window.

- **Free**: SSH and local terminals, file transfer over SFTP · FTP · FTPS, up to 2 servers at once, 3 quick commands, server status summary
- **Plus**: unlimited connections and quick commands, editing server files, server search, compare and sync, port forwarding, sending one command to several servers, status alerts, terminal AI (your own API key or a local model)

Every Plus feature is open for the first 30 days without a key. After that only Plus features are locked. Free may be used at work. The interface is available in Korean, English, Japanese and Simplified Chinese.

**Install**: download `FeatherShell-x.y.z-setup.exe` from the [latest release](https://github.com/dooslab/feather-shell-release/releases/latest). Requires 64-bit Windows 10 or later. The installer is not code-signed yet, so SmartScreen may show a warning; compare the file with the `.sha256` file in the release first.

This repository only distributes installers. The automatic `Source code` archives contain this page and its images, not the program's source.
