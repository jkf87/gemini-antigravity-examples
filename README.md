# AI CLI 커스텀 명령어 예제

이 저장소는 두 가지 AI CLI 도구의 커스텀 명령어/워크플로우 만드는 방법을 예제와 함께 설명합니다.

| 도구 | 커스텀 명령어 위치 | 파일 형식 |
|------|-------------------|----------|
| **Gemini CLI** | `.gemini/commands/` | `.toml` |
| **Antigravity** | `.agent/workflows/` | `.md` |

---

## 1. Gemini CLI 커스텀 명령어

### 개요

Gemini CLI의 커스텀 명령어는 자주 사용하는 프롬프트를 저장해두고 간단하게 호출할 수 있는 기능입니다.

### 저장 위치

- **사용자 범위** (모든 프로젝트): `~/.gemini/commands/`
- **프로젝트 범위** (현재 프로젝트만): `.gemini/commands/`

### 파일 구조 (.toml)

```toml
name = "명령어이름"           # 필수: 명령어 호출 이름
description = "설명"          # 선택: 명령어 설명
prompt = "프롬프트 내용"      # 필수: 실행할 프롬프트
usage = "사용법 예시"         # 선택: 도움말에 표시
```

### 플레이스홀더

- `{{.input}}` - 사용자 입력 텍스트로 대체됨
- `{{.args}}` - 인자로 대체됨

### 예제: clickbait 명령어

`.gemini/commands/clickbait/clickbait.toml`:

```toml
name = "clickbait"
description = "Generates a clickbait title in Korean based on the provided text."
prompt = "다음 텍스트의 핵심 내용을 파악해서, 사람들이 궁금해하고 클릭하고 싶어 미치겠는 자극적인 어그로성 제목을 한국어로 5개 만들어줘. 그냥 내용을 요약하는게 아니라, 일부러 과장하고 더 자극적으로 만들어야 해. {{.input}}"
usage = "gemini clickbait <text>"
```

### 사용법

```bash
gemini clickbait "여기에 텍스트를 입력하세요"
```

### 하위 폴더로 그룹화

`.gemini/commands/git/commit.toml` → `gemini git:commit`으로 호출

---

## 2. Antigravity 워크플로우

### 개요

Antigravity의 워크플로우는 여러 단계로 이루어진 복잡한 작업을 마크다운 파일로 정의하여 에이전트가 순차적으로 실행하도록 합니다.

### 저장 위치

- **프로젝트 범위**: `.agent/workflows/`

### 파일 구조 (.md)

```markdown
---
description: 워크플로우 설명
---
1. 첫 번째 단계
2. 두 번째 단계
3. 세 번째 단계
...
```

### 예제: fix_transcript 워크플로우

`.agent/workflows/fix_transcript.md`:

```markdown
---
description: Fix potential errors in a transcribed script
---
1. Read the content of the transcript file specified by the user.
2. Analyze the text to identify words that seem contextually incorrect (e.g., homophones, nonsensical phrases) which are common in speech-to-text.
3. Create a list of these potential errors along with suggested corrections.
4. Ask the user for confirmation on the corrections.
5. Apply the confirmed corrections to the file.
```

### 사용법

```bash
# Antigravity 채팅에서
@fix_transcript

# 또는 자연어로 요청
"transcript 오류 수정해줘"
```

---

## 빠른 시작

### Gemini CLI 커스텀 명령어 만들기

```bash
# 1. 디렉토리 생성
mkdir -p .gemini/commands

# 2. 명령어 파일 생성
cat > .gemini/commands/summarize.toml << 'EOF'
name = "summarize"
description = "텍스트를 3줄로 요약"
prompt = "다음 텍스트를 핵심만 추려서 3줄로 요약해줘: {{.input}}"
usage = "gemini summarize <text>"
EOF

# 3. 사용
gemini summarize "긴 텍스트..."
```

### Antigravity 워크플로우 만들기

```bash
# 1. 디렉토리 생성
mkdir -p .agent/workflows

# 2. 워크플로우 파일 생성
cat > .agent/workflows/code_review.md << 'EOF'
---
description: 코드 리뷰 수행
---
1. 사용자가 지정한 파일을 읽는다.
2. 코드의 잠재적 버그, 성능 이슈, 가독성 문제를 분석한다.
3. 개선 제안 목록을 작성한다.
4. 사용자에게 리뷰 결과를 보여주고 수정 여부를 확인한다.
5. 확인된 수정사항을 적용한다.
EOF

# 3. 사용
# @code_review 또는 "코드 리뷰해줘"
```

---

## 디렉토리 구조

```
.
├── .agent/
│   └── workflows/
│       └── fix_transcript.md      # Antigravity 워크플로우
├── .gemini/
│   └── commands/
│       └── clickbait/
│           └── clickbait.toml     # Gemini CLI 커스텀 명령어
└── README.md
```

---

## 설치 경로 가이드 (OS별)

### Gemini CLI

| 범위 | macOS/Linux | Windows |
|------|-------------|---------|
| **전역 (사용자)** | `~/.gemini/commands/` | `%USERPROFILE%\.gemini\commands\` |
| **프로젝트** | `<프로젝트>/.gemini/commands/` | `<프로젝트>\.gemini\commands\` |

#### 경로 확인 방법

**macOS/Linux:**
```bash
# 전역 경로 확인
echo ~/.gemini/commands
# 출력: /Users/<사용자명>/.gemini/commands

# 전역 디렉토리 생성
mkdir -p ~/.gemini/commands
```

**Windows (PowerShell):**
```powershell
# 전역 경로 확인
echo $env:USERPROFILE\.gemini\commands
# 출력: C:\Users\<사용자명>\.gemini\commands

# 전역 디렉토리 생성
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.gemini\commands"
```

**Windows (CMD):**
```cmd
# 전역 경로 확인
echo %USERPROFILE%\.gemini\commands
# 출력: C:\Users\<사용자명>\.gemini\commands

# 전역 디렉토리 생성
mkdir %USERPROFILE%\.gemini\commands
```

---

### Antigravity

| 범위 | macOS/Linux | Windows |
|------|-------------|---------|
| **전역 (사용자)** | `~/.agent/workflows/` | `%USERPROFILE%\.agent\workflows\` |
| **프로젝트** | `<프로젝트>/.agent/workflows/` | `<프로젝트>\.agent\workflows\` |

#### 경로 확인 방법

**macOS/Linux:**
```bash
# 전역 경로 확인
echo ~/.agent/workflows
# 출력: /Users/<사용자명>/.agent/workflows

# 전역 디렉토리 생성
mkdir -p ~/.agent/workflows
```

**Windows (PowerShell):**
```powershell
# 전역 경로 확인
echo $env:USERPROFILE\.agent\workflows
# 출력: C:\Users\<사용자명>\.agent\workflows

# 전역 디렉토리 생성
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.agent\workflows"
```

**Windows (CMD):**
```cmd
# 전역 경로 확인
echo %USERPROFILE%\.agent\workflows
# 출력: C:\Users\<사용자명>\.agent\workflows

# 전역 디렉토리 생성
mkdir %USERPROFILE%\.agent\workflows
```

---

### 우선순위

두 도구 모두 **프로젝트 범위 설정이 전역 설정보다 우선**합니다.

같은 이름의 명령어/워크플로우가 있을 경우:
1. 프로젝트 `.gemini/` 또는 `.agent/` (우선)
2. 전역 `~/.gemini/` 또는 `~/.agent/`

---

## 참고 자료

- [Gemini CLI 공식 문서](https://github.com/google-gemini/gemini-cli)
- [Antigravity 공식 문서](https://docs.antigravity.dev)
