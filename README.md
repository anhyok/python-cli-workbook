# 웹 복붙을 넘어 터미널(CLI)로 AI와 협업하기

**파이썬 프로그래밍 2학기 종강 실전 특강 (4시간) 실습 워크북**  
한국폴리텍대학 사이버보안과 교수 안혁

---

## 📌 특강 개요 및 3대 원칙

웹 브라우저 AI 채팅창에 코드를 복사·붙여넣기 하는 방식에서 벗어나, 로컬 터미널과 에디터 환경에서 AI 에이전트(`agy`)와 파이썬 코드(`google-genai`)를 통제·감사·검증하며 협업하는 4시간 실전 워크북입니다.

1. **브라우저 차단:** 환경 세팅이 끝나면 웹 브라우저 AI 채팅창을 완전히 닫고 터미널과 에디터만 사용합니다.
2. **변경 내역 감사:** AI가 파일을 수정할 때마다 `/diff` (`Per Turn`)로 변경된 줄을 직접 감사하고, 잘못 지워진 코드는 즉시 복구합니다.
3. **설명 가능한 코드:** 동작 원리와 '**왜(Why)**'를 스스로 설명할 수 없는 코드는 수용하지 않습니다.

---

## 🛠️ 실습 환경 및 사전 준비

* **운영체제:** Windows (PowerShell), Linux, macOS
* **필수 도구:** VS Code, Python 3, Antigravity CLI (`agy`), `google-genai` 파이썬 패키지
* **계정 및 API 키:**
  * **1·2·4교시 (`agy` CLI):** 학교 계정(Google Workspace) 또는 개인 `@gmail.com` 계정 로그인
  * **3교시 (`my_cli.py` API 호출):** [Google AI Studio](https://aistudio.google.com)에서 개인 `@gmail.com` 계정으로 발급한 무료 `GEMINI_API_KEY` (`gemini-3.5-flash-lite` 모델 사용)

```bash
# 1. Antigravity CLI(agy) 설치
# [Windows PowerShell]
irm [https://antigravity.google/cli/install.ps1](https://antigravity.google/cli/install.ps1) | iex

# [Linux / macOS]
curl -fsSL [https://antigravity.google/cli/install.sh](https://antigravity.google/cli/install.sh) | bash

# 2. 실습 작업 폴더 생성 및 3교시용 SDK 설치
mkdir ai_cli_lab && cd ai_cli_lab
pip install google-genai
```

---

## 📚 커리큘럼 구성 (4시간)

| 구분 | 시간 | 주제 및 핵심 학습 내용 | 실습 산출물 |
| :--- | :--- | :--- | :--- |
| **프롤로그** | 1교시 전반 (25분) | VS Code 터미널 환경 구성, `agy` 설치 및 로그인 | `ai_cli_lab/` |
| **제1장** | 1교시 후반 | `GEMINI.md` 규칙 파일로 AI 코딩 방식 고정 및 `/diff` 변경 감사 | `baseball_cli/game.py`, `GEMINI.md` |
| **제2장** | 2교시 | `unittest` 기반 자동 테스트 작성 및 요구사항 변경 후 회귀 검증 | `calc_cli/converter.py`, `test_converter.py` |
| **제3장** | 3교시 | 파이썬 코드로 Gemini API 직접 호출 및 `application/json` 구조화 제어 | `todo_cli/my_cli.py`, `tasks.json` |
| **제4장** | 4교시 | 결함 진단 우선 원칙, `/diff` 감사를 통한 보안 코드 복구, '왜(Why)' 주석 작성 | `review_cli/file_tool.py` |
| **부록** | 상시 참고 | 3·4교시 실습 시작 코드 원본 백업 및 원클릭 코드 복사 | 부록 1·2 수록 |

---

## 📂 실습 디렉터리 구조

```text
ai_cli_lab/
├── baseball_cli/           # 1교시: 규칙 파일(GEMINI.md) 기반 3자리 숫자 야구 게임
│   ├── GEMINI.md
│   ├── game.py
│   └── best_score.txt
├── calc_cli/               # 2교시: unittest 자동 검증 길이·온도·무게 단위 변환기
│   ├── converter.py
│   └── test_converter.py
├── todo_cli/               # 3교시: Gemini API JSON 파싱 자연어 할 일 관리 CLI
│   ├── my_cli.py
│   └── tasks.json
└── review_cli/             # 4교시: 보안 결함 진단 및 /diff 복구 실습
    ├── file_tool.py
    └── memos/
```

---

## 🖥️ 워크북 사용 안내

* **`index.html` (웹 워크북):** GitHub Pages 또는 로컬 웹 브라우저에서 열람할 수 있습니다.
* **A4 인쇄 및 PDF 저장:** 페이지 상단 우측의 **`🖨️ A4 인쇄 / PDF 저장`** 버튼을 누르면 화면 도구모음이 자동으로 숨겨지고 A4 용지 규격에 맞춰 출력됩니다.
* **실습 시작 코드 복사:** 워크북 맨 뒤 **부록 1(`my_cli.py`)**과 **부록 2(`file_tool.py`)**의 **`📋 코드 복사`** 버튼을 누르면 들여쓰기가 유지된 상태로 클립보드에 복사됩니다.
