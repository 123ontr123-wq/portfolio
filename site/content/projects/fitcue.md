+++
title = "FitCue — AI 기반 맞춤형 운동 자세 보조 시스템 (팀)"
date = "2026-12-10"
description = "산학실전캡스톤3 · 팀 올헬스 · 안정성 모듈 담당"
tags = ["Python", "MediaPipe", "FastAPI", "캡스톤"]
+++

## 개요 {#summary}

| 항목 | 내용 |
| --- | --- |
| 구분 | 2026학년도 산학실전캡스톤3, 팀 **올헬스** (멘토 기업: 올포랜드) |
| 기간 | 2026년 2학기 |
| 내 담당 | 자가조정 동작 안정성 — 사용자별 안정성 점수 모듈(`stability/`) |
| 코드 | [jkl0133/ai-fitness-coach](https://github.com/jkl0133/ai-fitness-coach) · 내 모듈 [stability/](https://github.com/jkl0133/ai-fitness-coach/tree/main/stability) |
| 시연 | [배포 데모 (Render 무료 플랜, 첫 접속이 느릴 수 있음)](https://fitcue-kv8p.onrender.com/) |

운동 영상에서 관절 각도를 뽑아 반복 횟수·흔들림·안정성을 계산하고, 사용자별 목표 가동범위를 조정한 뒤 LLM 코칭 문장으로 알려 주는 시스템입니다. 대상 운동은 스쿼트와 런지(측면 촬영)입니다.

## 주요 기능 {#features}

- MediaPipe 랜드마크 → 관절 각도 → 반복 횟수 → 세트 요약
- 사용자별 안정성 점수(흔들림·멈춤·협응·깊이 재현성)
- 세트 결과로 다음 목표 가동범위를 조정하는 개인화 엔진
- 규칙 + LLM 코칭 문장, 폰 브라우저 실시간 촬영·분석(FastAPI)

## 내 역할과 기여 {#role}

- **안정성 모듈 구현** ([커밋 297f37f](https://github.com/jkl0133/ai-fitness-coach/commit/297f37f)): `stability.py`, 테스트 15개, README.
  세트마다 0~100점 안정성 점수를 사용자별 기준으로 계산해, 개인화 모듈이 읽는 자리(`stability_score`)에 넣습니다. 그래서 개인화 모듈 코드를 고치지 않고 바로 연결됩니다.
- 참고 논문(고관절-무릎 협응, 재활 시스템 보정 방식)을 조사해 안정성 기준을 정했습니다.
- 처음에는 목표 각도 자동 조정까지 만들었지만, 팀원이 이미 개인화(목표 가동범위 자가조정) PR을 올린 것을 확인하고 겹치는 부분을 빼고 안정성 점수 계산만 남겼습니다.
- PC에서 서버를 띄워 폰으로 실제 촬영 테스트를 하고, "전신이 화면에 다 나와야 해서 불편하다"는 점을 확인해 엉덩이·무릎·발목만 보이면 된다는 개선안을 팀에 전달했습니다.

## 실행 방법 {#run}

```bash
git clone https://github.com/jkl0133/ai-fitness-coach.git
cd ai-fitness-coach/stability
python test_stability.py      # 15개 테스트
# step2~step5 실행 후
python stability.py --summary ../fitcue-data/session_summary.json --angles ../fitcue-data/angles.csv
```

전체 설치(Python 3.10~3.11, `pip install -r requirements.txt`)는 저장소 README를 따릅니다.

## 배운 점 {#lessons}

- 팀 작업에서는 코드를 쓰기 전에 다른 사람의 PR과 담당 범위를 먼저 확인해야 중복을 줄일 수 있다는 것을 배웠습니다.
- 다른 모듈의 입력 형식에 맞춰 출력하면, 남의 코드를 건드리지 않고도 기능을 연결할 수 있었습니다.
