# Modula (모듈라) 공식 배포 채널

Modula 데스크톱 앱의 공식 설치 파일 및 인앱 자동 업데이트 배포 저장소입니다.

> **참고**: GitHub 일반 파일(100MB 제한) 정책상 용량이 큰 설치 파일(~173MB)은 코드 목록이 아닌 우측 **[Releases](https://github.com/skulter/modula-releases/releases/latest)** 자산에 업로드되어 있습니다. 아래 링크를 클릭하면 바로 다운로드됩니다.

## 최신 버전 다운로드 (`v0.3.1`)

| 운영체제 | 파일명 | 용도 | 다운로드 |
|---|---|---|---|
| **macOS (Apple Silicon / M1~M4)** | `Modula-0.3.1-mac-arm64.dmg` (173 MB) | 최초 설치용 디스크 이미지 | [DMG 다운로드](https://github.com/skulter/modula-releases/releases/download/v0.3.1/Modula-0.3.1-mac-arm64.dmg) |
| **macOS (Apple Silicon / M1~M4)** | `Modula-0.3.1-mac-arm64.zip` (173 MB) | 인앱 자동 업데이트 / 압축 해제 실행 | [ZIP 다운로드](https://github.com/skulter/modula-releases/releases/download/v0.3.1/Modula-0.3.1-mac-arm64.zip) |
| **Windows (64-bit / x64)** | `Modula-0.3.1-win-x64-setup.exe` (170 MB) | 최초 설치 및 인앱 자동 업데이트 | [EXE 다운로드](https://github.com/skulter/modula-releases/releases/download/v0.3.1/Modula-0.3.1-win-x64-setup.exe) |
| **체크섬 (공통)** | `SHA256SUMS.txt` | 무결성 검증용 SHA-256 목록 | [SHA256SUMS.txt](https://github.com/skulter/modula-releases/releases/download/v0.3.1/SHA256SUMS.txt) |

- 전체 릴리즈 노트 및 이전 버전 보기: **[Modula Releases](https://github.com/skulter/modula-releases/releases)**

### `v0.3.1` 주요 업데이트
- **새 상세페이지 만들기 상단 AI 모델(LLM) 선택 바 상시 노출** (1·2단계 모두에서 ChatGPT / 클로드 / 제미나이 · 모델 · 에포트 즉시 선택)
- **2단계 "프롬프트로 기획 다듬기" 줄바꿈 지원 및 증분 수정** (`Enter` 줄바꿈, `Ctrl/Cmd+Enter` 실행, 현재 편집 중인 기획안·컬러 보존)
- **Antigravity(Gemini/Claude) 상세페이지 브리프 생성 안정화** 및 오류 알림·취소 재시도 처리 개선

## 설치 안내

- **macOS**: DMG를 열어 `Modula.app`을 `Applications` 폴더로 복사하세요. 최초 실행 시 Gatekeeper 경고가 표시되면 `Modula.app` 우클릭 → **열기** 또는 **시스템 설정 → 개인정보 보호 및 보안 → 확인 없이 열기**로 실행할 수 있습니다.
- **Windows**: `Modula-0.3.1-win-x64-setup.exe`를 실행하세요. SmartScreen 경고가 표시되면 **추가 정보 → 실행**을 선택해 설치할 수 있습니다.
- **자동 업데이트**: `v0.3.0` 이상이 설치되어 있으면 앱 상단 **업데이트** 버튼으로 새 버전을 원클릭 자동 업데이트할 수 있습니다.

## SHA-256 체크섬 (`v0.3.1`)

```text
81944f2d75e0a29eeaf0fd78899df4fafffcb9f25a95401a96a1093c1c46d4b3  Modula-0.3.1-mac-arm64.dmg
3052e419ed74183cdcf50045a29fbabdca7131623973570b4b471563144be3d2  Modula-0.3.1-mac-arm64.zip
f56ec4f03640d3717567a86e3bd6fbd2deb0d9350f14bfceb5ebca580418ae6b  Modula-0.3.1-win-x64-setup.exe
```
