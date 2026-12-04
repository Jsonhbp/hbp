# hbp

연구 문서 작업의 진행 상태와 운영 지침을 기기와 대화가 달라져도 이어가기 위한 프로젝트다.

GitHub 저장소: [Jsonhbp/hbp](https://github.com/Jsonhbp/hbp)

## 다른 컴퓨터에서 시작

1. GitHub Desktop에서 `Jsonhbp/hbp`를 clone하거나 아래 명령을 실행한다.

   ```sh
   git clone https://github.com/Jsonhbp/hbp.git
   cd hbp
   ```

2. Codex에서 clone한 `hbp` 폴더를 열고 다음과 같이 요청한다.

   > 이전 작업 이어서 해 줘. AGENTS.md, STATUS.md, PLAN.md, TASKS.md, DECISIONS.md를 읽고 현재 상태와 승인 범위를 확인해 줘.

3. 원본 문서, 수정본과 상세 검토 기록은 기관에서 승인한 경로로 별도 확보한다. GitHub clone만으로 연구 문서가 전달되지는 않는다.
4. 필요하면 `config/config.example.json`을 루트의 `config.local.json`으로 복사하고 해당 기기의 경로와 승인 범위를 기록한다. 기존 설정은 덮어쓰지 않는다.
5. 해당 기기에서 자료를 처리할 수 있는지 확인한 뒤 문서 작업을 재개한다. 경로 설정만으로 처리나 외부 공유가 승인되지는 않는다.

이미 clone했다면 기존 변경을 보존하고 AGENTS.md의 Git 시작 절차를 따른다.

## 파일의 역할

| 위치 | 역할 | GitHub 공유 |
| --- | --- | --- |
| 루트 Markdown 문서 | 운영 지침, 진행 상태, 다음 작업 | 검토 및 승인된 내용만 |
| `config/config.example.json` | 기기별 설정 작성용 예시 | 포함 |
| `config.local.json` | 실제 자료 경로와 승인 범위 | 제외 |
| `local/originals/` | 사용자가 제공한 원본의 보존 사본 | 제외 |
| `local/revised/` | 원본과 분리한 Word 수정본 | 제외 |
| `local/review/` | 수정 전후 대조와 상세 검토 기록 | 제외 |
| `.work/` | 작업용 스크립트와 임시 파일 | 제외 |

문서 작업은 로컬 파일에서 진행한다. 현재 공유 저장소에 분석 프로그램이나 자동 실행 파이프라인은 없다. 최신 미완료 항목은 STATUS.md와 TASKS.md를 확인한다.

GitHub는 보호된 연구 자료의 기기 간 이동 수단으로 사용하지 않는다. 비공개 저장소도 외부 공유로 취급한다.
