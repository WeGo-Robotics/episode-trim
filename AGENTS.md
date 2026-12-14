# AGENTS.md — episode-trim

PIPER Studio 플러그인(외부 저장소). 사용법은 README.md, 규칙·근거는 DESIGN.md.
전체 플러그인 계약: PIPER Studio 저장소의 `feature/plugins.md` (SDK 에 `piper-plugin docs` 가 생기면 그것이 정본).

## 하지 말 것
- `requirements.txt` 에 SDK(`piper_plugin`·`piper_bus`·`piper_shm`, `wego-piper-*`)를 적지 않는다 — 게이트웨이의 SDK 를 가린다.
- 화면에서 `alert`·`confirm` 을 쓰지 않는다 — heartbeat 가 멈춰 녹화·추론이 강제 종료된다.
- 원본 데이터셋을 바꾸지 않는다. 결과는 새 이름의 사본으로 만든다.
- 폴더 이름을 바꾸지 않는다 — 폴더 이름 = `plugin.yaml` 의 `name`.

## 순서
1. 고칠 때마다 `piper-plugin check . --json`
2. python -m pytest -q tests
3. 로봇·시뮬에서 `piper-plugin run .` 또는 zip 을 Studio [플러그인 설치]로 올려 화면에서 확인
4. 릴리스: `plugin.yaml` 의 version 을 올리고 태그 `v<version>` → zip(폴더 `episode-trim/` 하나, `.git`·`__pycache__`·`.venv`·`.runtime`·`dist`·`.github` 제외)을 릴리스에 첨부.
   SDK 에 `pack` 이 생기면 `piper-plugin pack .` 으로 대신한다.

## 끝내는 기준
- `check` 통과, 시험 통과, Studio 화면에서 한 번 돌려 봄.
- 판정·자르기 규칙을 바꿨으면 DESIGN.md 의 기준표와 README 를 같이 고쳤다.
