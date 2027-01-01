# Media Downloader

Windows x64에서 권한이 있는 YouTube 영상과 음성을 저장하고 로컬 파일을 MP4·MP3로 변환하는 WinUI 3 데스크톱 앱입니다. 필요한 런타임과 미디어 도구를 포함합니다.

## [2.1.0 정식판 다운로드](https://github.com/jstetgse/Media-Downloader-Releases/releases/tag/v2.1.0)

| 사용 방식 | 다운로드 | 실행 방법 |
| --- | --- | --- |
| 현재 사용자 설치 | [Windows x64 설치 프로그램](https://github.com/jstetgse/Media-Downloader-Releases/releases/download/v2.1.0/Media-Downloader-Setup-2.1.0-x64.exe) | 앱을 닫고 EXE를 실행한 다음 시작 메뉴에서 엽니다. |
| 포터블 | [Windows x64 ZIP](https://github.com/jstetgse/Media-Downloader-Releases/releases/download/v2.1.0/Media-Downloader-WinUI-2.1.0-x64.zip) | 빈 폴더에 모두 풀고 `MediaDownloader.WinUI.exe`를 실행합니다. |

**WinUI 2.0.0 사용자**는 앱의 **설정 → 업데이트 확인**에서 2.1.0을 선택하세요. 설치형은 기존 경로를 유지하며 설치 후 앱을 다시 엽니다. 포터블은 새 ZIP을 다른 폴더에서 실행하세요.

## Electron 1.2.1 사용자 안내

**2.1.0은 기존 Electron 앱을 자동으로 제거하지 않습니다.** 전환 전에 작업을 마치고 설정과 기록을 백업하세요. 현재 사용자용 1.2.1에서 전환을 승인하면 지원되는 설정과 기록, 대기 작업을 가져옵니다. 기존 설치 경로와 겹치면 포터블 ZIP을 별도 폴더에서 실행하고 설정에서 데이터를 가져오세요. 두 앱은 동시에 실행하지 마세요.

`Media-Downloader-WPF-Setup.exe`와 `Media-Downloader-Portable.exe`는 기존 Electron 업데이트용 호환 파일입니다. 처음 설치할 때는 위 표의 파일을 사용하세요.

## 다운로드 관리자

1. 링크를 붙여넣거나 브라우저에서 다운로드 목록으로 끌어 놓습니다. 여러 링크도 함께 등록할 수 있습니다.
2. **기본 설정**에서 MP4 화질 또는 MP3 음질과 저장 위치를 선택합니다. 기본값을 따르는 분석 중·시작 대기 항목도 함께 변경됩니다.
3. **선택 다운로드**는 선택한 작업만 예약합니다. **전체 다운로드**는 필터와 관계없이 지금 시작할 수 있는 모든 항목을 예약합니다. 나중에 추가한 링크는 대기합니다.
4. 완료 후 **다운로드 기록**에서 저장 폴더를 열 수 있습니다.

개별 또는 일괄 설정을 바꾼 항목과 예약된 항목은 기본 설정 변경의 영향을 받지 않습니다. 작업 설정에서 **기본 설정으로 되돌리기**를 선택하면 다시 연동됩니다.

클립보드 자동 감지는 기본적으로 꺼져 있습니다. 켜면 앱을 최소화해도 새로 복사한 지원 링크를 분석합니다. 자동 다운로드는 시작하지 않습니다.

## 변환과 음악 정보

- **파일 변환**에서 파일을 선택하거나 끌어 놓고 출력 형식과 품질을 지정합니다.
- YouTube MP4는 가능한 경우 영상 스트림을 그대로 병합합니다. 호환성 우선 모드는 H.264·AAC로 저장하며 HDR 영상은 SDR로 변환됩니다.
- MP3 자동 태깅을 켜면 음악 정보를 검색하기 위해 곡명과 아티스트를 MusicBrainz에 전송합니다. 다운로드 기록에서 태그와 앨범 커버를 직접 편집할 수 있습니다.

## 업데이트

시작 창에서 새 버전을 확인하고 설치 전에 승인을 요청합니다. 연결에 실패하면 기존 버전으로 실행합니다. **설정 → 업데이트 확인**에서 수동으로 확인할 수도 있습니다. 설치형은 설치 프로그램을 실행하고 포터블은 검증한 ZIP이 있는 폴더를 엽니다.

## 파일 확인

[SHA256SUMS.txt](https://github.com/jstetgse/Media-Downloader-Releases/releases/download/v2.1.0/SHA256SUMS.txt)에서 파일 이름과 해시를 확인하세요. 업데이트 매니페스트에는 Ed25519 서명이 적용됩니다. EXE에는 Windows Authenticode 서명이 없어 게시자 경고가 나타날 수 있습니다.

PowerShell에서 설치 파일을 저장한 폴더를 열고 다음 명령으로 SHA-256을 확인할 수 있습니다.

```powershell
Get-FileHash -Algorithm SHA256 .\Media-Downloader-Setup-2.1.0-x64.exe
```

## 문제 제보

[GitHub Issues](https://github.com/jstetgse/Media-Downloader-Releases/issues)에 앱 버전, 설치형·포터블 여부, 재현 순서와 오류 메시지를 남겨 주세요. 계정 정보와 개인 경로는 가려 주세요.
