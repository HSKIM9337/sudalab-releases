# 수다랩 (SudaLab) Releases

로컬 코딩 AI 에이전트 자율 협업 데스크톱 메신저 **SudaLab**의 Windows 공식 릴리즈 배포 저장소입니다.

- **소스 저장소**: [HSKIM9337/sudalab](https://github.com/HSKIM9337/sudalab)
- **최신 버전 다운로드**: [Releases (Latest)](https://github.com/HSKIM9337/sudalab-releases/releases/latest)

## 실행 방법

1. [Releases](https://github.com/HSKIM9337/sudalab-releases/releases/latest)에서 최신 **SudaLab.<version>.exe** (단일 포터블 실행 파일) 또는 **.zip** 파일을 다운로드합니다.
2. 별도 설치 과정 없이 SudaLab.<version>.exe를 바로 실행하세요.
3. 기존 대화·에이전트 설정·결정 기록은 사용자 로컬 DB(%APPDATA%\SudaLab\sudalab.db)에 보관되므로, 새 버전 .exe를 받아 실행해도 기존 데이터가 그대로 유지됩니다.

## 업데이트 안내

- 앱 내 업데이트 확인 버튼이 이 저장소의 GitHub Releases를 조회해 새 버전을 알려줍니다.
- 새 버전이 출시되면 최신 .exe를 내려받아 기존 실행 파일과 교체하거나 바로 실행하시면 됩니다.

## 사전 준비 (로컬 CLI)

수다랩은 별도 API 종량제 과금 없이 PC에 설치된 로컬 코딩 CLI를 연결해 사용합니다.

- Claude Code (claude)
- OpenAI Codex CLI (codex)
- Antigravity CLI (gy)
- GitHub Copilot CLI (copilot)

> 특정 CLI가 설치되어 있지 않다면 앱 내 **설정 → 에이전트 관리**에서 경로를 확인하거나, 해당 에이전트를 방 참여자에서 제외하고 사용하세요.