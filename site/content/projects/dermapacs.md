+++
title = "DermaPACS-Edu — 교육용 피부경 영상 웹 PACS (팀)"
date = "2026-12-15"
description = "초급프로젝트 PBL Term Project — 4인 팀, 검토 흐름·특화 기능 담당"
tags = ["Python", "Streamlit", "Firestore", "pytest", "영상처리"]
+++

## 개요 {#summary}

| 항목 | 내용 |
| --- | --- |
| 구분 | 2026학년도 초급프로젝트 PBL Term Project (**4인 팀**, 팀원 4) |
| 기간 | 2026년 11월 ~ 2026년 12월 |
| 내 담당 | 검토 흐름(상태 전이·작업 목록)과 특화 기능(유사 병변 검색) |
| 코드 | [reperst213/edu-web-pacs](https://github.com/reperst213/edu-web-pacs) |
| 시연 | [배포 서비스](http://s.jedutools.io:50076) · [시연 영상(3분 30초)](https://drive.google.com/file/d/1uYwnveyykMznognstcTgqmhpd0dEaYYL/view?usp=sharing) |

피부경(dermoscopy) 컬러 DICOM을 등록·조회·처리·검토하는 **교육용 웹 PACS**입니다. 공개 데이터(ISIC)만 쓰며, 모든 결과는 교육용이고 진단용이 아닙니다.

## 주요 기능 {#features}

- 케이스·영상 등록과 검색, 이미지 뷰어(확대·이동·원본/결과 비교)
- 영상처리 알고리즘과 ROI 분석(평균·분산·히스토그램)
- 역할(등록 담당자·검토자·관리자)별 권한과 검토 상태(접수 → 배정 → 검토 중 → 완료, 보완 요청)
- 메모·리포트·처리 이력 저장
- **특화 기능:** ROI 특징 기반 유사 병변 검색과 근거 비교 카드

사용 기술: Python 3.12, Streamlit, Firebase Authentication, Cloud Firestore, OpenCV·NumPy, pytest, JCloud 배포

## 내 역할과 기여 {#role}

팀 프로젝트이므로 **제가 맡아 PR로 올리고 병합된 부분만** 적습니다.

| PR | 내용 |
| --- | --- |
| [#61](https://github.com/reperst213/edu-web-pacs/pull/61) | 검색 대상 썸네일 생성 스크립트(`build_features.py thumbs`, 긴 변 512px) |
| [#62](https://github.com/reperst213/edu-web-pacs/pull/62) | `review.transition()` — 계획서 4장 상태 전이 7개(T1~T7)만 허용, 트랜잭션·version 충돌 처리 ([Issue #31](https://github.com/reperst213/edu-web-pacs/issues/31)) |
| [#63](https://github.com/reperst213/edu-web-pacs/pull/63) | 작업 목록 `worklist()`, P1 탭, P4 케이스 상세 화면 |
| [#106](https://github.com/reperst213/edu-web-pacs/pull/106) | 유사 병변 검색 — 75차원 특징 추출, 특징 행렬, 검색 서비스, P6 화면 |

- 다른 팀원 PR 리뷰·승인(테스트 실행 후 코멘트)
- 보고서의 상태전이도(1.5), 특화 기능과 결과(4장), 시나리오 검증 S08·S10 작성

AI(Claude)를 코드 초안과 리뷰 반영에 활용했고, PR마다 `docs/ai_usage/PR-번호.md`에 도구·범위·직접 확인한 내용을 기록했습니다.

## 결과 {#result}

- 유사 병변 검색: 검색 대상 1,073장 중 902장이 검색되고, 분할에 실패한 171장은 `failed`로 표시되어 검색에서 빠집니다.
- 같은 환자·같은 병변·공식 중복·분할 실패 사례는 검색 결과에서 제외하고, 처리 알고리즘 버전이 다르면 검색을 거부합니다.
- 상태 전이: 허용된 7개 외의 모든 조합을 세 역할로 시도하면 `InvalidTransition`으로 거부되는지 테스트로 확인했습니다.
- 담당 테스트 파일(`test_state_machine.py`, `test_search.py`, `test_build_features.py`) 68개 통과.

## 실행 방법 {#run}

```bash
git clone https://github.com/reperst213/edu-web-pacs.git
cd edu-web-pacs
uv sync
cp .env.example .env          # APP_MODE=local 이면 로그인 없이 실행
uv run streamlit run app.py   # http://localhost:8080
uv run pytest -q
```

## 배운 점 {#lessons}

- 상태를 바꾸는 길을 함수 하나로 모으고, 확인 순서(전이 규칙 → 권한 → version → 조건)를 정해 두니 화면 버튼을 숨기는 것만으로는 막을 수 없는 요청도 데이터 단계에서 거절할 수 있었습니다.
- 한계: 유사 검색의 정량 평가(V1~V3)는 기간 안에 하지 못했고, 동시 변경(S10)에서 거부 메시지가 의도와 다르게 나오는 점이 남아 있습니다.
