# 2048 Puzzle

Godot 4.6으로 만든 여러 모드의 2048 퍼즐 게임입니다. 게임 규칙과 화면 표현을 분리하고, 팝업을 열어도 진행 중인 게임 상태가 유지되는 화면 구조를 구현했습니다.

![Godot 4.6](https://img.shields.io/badge/Godot-4.6.1-478CBF?logo=godotengine&logoColor=white)
![GDScript](https://img.shields.io/badge/GDScript-Static_Typing-478CBF)
![Platform](https://img.shields.io/badge/Platform-Android_%7C_Web-green)
![License](https://img.shields.io/badge/License-MIT-blue)

**[웹에서 실행](https://aile1492.github.io/2048-puzzle-web)** · **[전체 포트폴리오](https://aile1492.notion.site/AI-Game-Development-Portfolio-33413eca6587815c98e5da909b315272)** · **[구조 문서](docs/architecture/system-architecture.md)** · **[게임 기획](design/gdd/game-concept.md)**

## 주요 특징

- **5가지 게임 모드**: 기본, 제한 없는 모드, 시간 제한, 일일 도전, 떨어지는 블록 모드
- **게임 규칙과 화면 분리**: `GridLogic`은 화면 노드 없이 독립적으로 실행하고 테스트할 수 있습니다.
- **3단계 화면 구조**: 기본 화면, 이동 화면, 팝업을 분리해 팝업이 게임 상태를 없애지 않습니다.
- **코드로 만든 UI**: 밝은 테마와 어두운 테마를 즉시 전환합니다.
- **게임 재화와 보조 기능**: 코인 보상과 4종의 보조 기능을 구현했습니다.

## 사용 기술

| 구분 | 내용 |
|---|---|
| 게임 엔진 | Godot 4.6.1 |
| 언어 | GDScript 정적 타입 사용 |
| 화면 크기 | 1080×1920 세로 화면 |
| 플랫폼 | Android, Web |
| 테스트 | GDScript `assert` 기반 단위 테스트 |
| 구조 | 9개의 Autoload 관리자와 독립 게임 로직 클래스 |

## 전체 구조

```mermaid
graph TD
    subgraph "공통 관리자"
        GM[GameManager]
        SM[SaveManager]
        AM[AudioManager]
        CM[CoinManager]
        TM[ThemeManager]
        SCR[ScreenManager]
        PM[PowerUpManager]
        AD[AdManager]
        AN[AnalyticsManager]
    end

    subgraph "3단계 화면 구조"
        TAB["기본 화면<br/>HomeScreen"]
        PUSH["이동 화면<br/>Game, Settings, Stats"]
        POP["팝업<br/>Pause, GameOver, Win"]
    end

    subgraph "게임 규칙"
        GL[GridLogic]
        DL[DropLogic]
    end

    subgraph "화면 표현"
        GB[GridBoard]
        DB[DropBoard]
    end

    SCR --> TAB & PUSH & POP
    GB -->|상태 읽기| GL
    DB -->|상태 읽기| DL
    PM --> CM & AD & SM
    GM --> SM
```

### 게임 규칙과 화면 표현 분리

`GridLogic`은 화면 트리 없이도 만들고 테스트할 수 있습니다. 화면을 그리는 `GridBoard`는 규칙을 직접 처리하지 않고 `GridLogic`의 상태를 읽어 애니메이션과 입력을 담당합니다.

이 구조를 떨어지는 블록 모드의 `DropLogic`과 `DropBoard`에도 적용해 같은 설계가 다른 게임 규칙으로 확장되는지 확인했습니다.

### 3단계 화면 구조

- 기본 화면은 항상 유지됩니다.
- 게임과 설정 화면은 화면 기록에 쌓입니다.
- 일시정지와 게임 종료 팝업은 기존 화면 위에 표시됩니다.
- 팝업을 닫으면 아래의 게임 상태가 그대로 유지됩니다.

## 게임 모드

| 모드 | 규칙 클래스 | 목표 | 특징 |
|---|---|---|---|
| 기본 | `GridLogic` | 2048 만들기 | 표준 4×4 게임판 |
| 자유 | `GridLogic` | 제한 없음 | 되돌리기 제한과 게임 종료 없음 |
| 시간 제한 | `GridLogic` | 높은 점수 | 120초 제한 |
| 일일 도전 | `GridLogic` | 목표 점수 달성 | 날짜별 동일한 게임 시작 상태 |
| 떨어지는 블록 | `DropLogic` | 2048 만들기 | 위에서 블록이 떨어지고 연쇄 합치기 발생 |

## 주요 설계 결정

| 결정 | 선택 | 이유 |
|---|---|---|
| 게임 규칙 | `RefCounted` | 화면 트리 없이 단위 테스트 가능 |
| UI 구성 | 코드로 생성 | 테마를 즉시 전환 가능 |
| 화면 이동 | 3단계 `CanvasLayer` | 팝업 아래의 게임 상태 유지 |
| 여러 모드 지원 | 화면 공유, 규칙 클래스 분리 | 공통 코드를 재사용하면서 규칙 확장 |
| 저장 | JSON, 지연 저장, 백업 | 강제 종료 시 데이터 손실 위험 감소 |

## 프로젝트 구조

```text
├── scripts/
│   ├── autoload/           # 공통 관리자
│   ├── game/               # 게임 규칙과 입력 처리
│   ├── ui/
│   │   ├── screens/        # 게임 화면
│   │   ├── popups/         # 팝업
│   │   └── components/     # 재사용 UI
│   └── utils/              # 색상, 일일 시작값, 진동
├── scenes/                 # Godot 화면 파일
├── assets/                 # 음악, 효과음, 아이콘
├── design/gdd/             # 게임 기획 문서
├── docs/architecture/      # 구조 문서
└── tests/                  # 게임 규칙 테스트
```

## 실행과 빌드

### 준비 사항

- [Godot 4.6.1](https://godotengine.org/download)

### 편집기에서 실행

```bash
godot --path . --editor
godot --path .
```

### Android 빌드

```bash
godot --path . --headless --export-release "Android" build/apk/2048-puzzle.apk
```

### Web 빌드

```bash
godot --path . --headless --export-release "Web" build/web/index.html
```

### 테스트 실행

```bash
godot --path . --headless --script tests/test_grid_logic.gd
```

## 프로젝트 규모

| 항목 | 수치 |
|---|---:|
| GDScript 코드 | 3,394줄 |
| 스크립트 파일 | 38개 |
| 화면 파일 | 22개 |
| 게임 모드 | 5개 |
| 단위 테스트 | 16개 |

## 라이선스

MIT
