# 수다랩 (SudaLab)

이미 쓰는 Claude Code와 Codex 같은 코딩 CLI를 한 채팅방에 모아 설계, 개발, 검수를 이어 가는 Windows용 무료 앱입니다. 이 저장소에서 실행 파일을 배포하고 제보를 받습니다. 소스 코드는 공개하지 않습니다.

**[최신 버전 다운로드](https://github.com/HSKIM9337/sudalab-releases/releases/latest)** · [문제 제보와 제안](https://github.com/HSKIM9337/sudalab-releases/issues)

## 준비물

- Windows 11 (x64)
- 아래 CLI 중 하나 이상 설치 및 로그인
  - Claude Code (`claude`)
  - OpenAI Codex CLI (`codex`)
  - Antigravity CLI (`agy`)
  - GitHub Copilot CLI (`copilot`)
  - Grok CLI (`grok`, 시험 지원)

수다랩은 무료이지만, 각 CLI의 구독료와 사용 한도는 별도입니다.

## 실행 방법

1. [최신 릴리즈](https://github.com/HSKIM9337/sudalab-releases/releases/latest)에서 `SudaLab.<버전>.exe`를 내려받습니다. 같은 파일을 압축한 `.zip`도 있습니다.
2. 설치 과정 없이 바로 실행합니다.

### Windows 경고가 나올 때

아직 코드 서명을 하지 않아 "알 수 없는 게시자"로 표시될 수 있습니다. PowerShell에서 파일의 SHA-256 값을 확인하고, 릴리즈 페이지의 파일 옆에 표시된 값과 **일치할 때만** 경고 창의 **추가 정보 → 실행**을 누르세요.

```powershell
Get-FileHash "$HOME\Downloads\SudaLab.<버전>.exe" -Algorithm SHA256
```

## 사용하기 전에

- 에이전트가 파일을 수정하고 명령을 실행합니다. Git으로 관리하는 폴더에서 사용하세요.
- 대화와 설정은 PC의 `%APPDATA%\SudaLab`에 저장됩니다. 요청과 필요한 코드는 연결한 CLI를 통해 해당 AI 서비스로 전송될 수 있습니다.

## 업데이트와 삭제

- 앱이 새 버전을 알려 줍니다. 새 파일로 바꿔 실행해도 대화와 설정은 유지됩니다.
- 삭제하려면 앱을 종료하고 실행 파일을 지우세요. 대화와 설정까지 지우려면 `%APPDATA%\SudaLab` 폴더도 삭제하세요.

## 제보

앱의 **제보 · 개선** 버튼이나 [GitHub Issues](https://github.com/HSKIM9337/sudalab-releases/issues)를 이용해 주세요. 누구나 볼 수 있으므로 회사 코드, 비밀번호, 개인정보는 빼고 적어 주세요.

---

수다랩은 개인이 만든 독립 프로그램이며 Anthropic, OpenAI, Google, GitHub, xAI와 제휴 관계가 없습니다.
