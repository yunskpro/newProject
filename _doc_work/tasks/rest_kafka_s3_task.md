---
name: rest_kafka_s3_task
description: Issue1 REST → Kafka → S3 실행 체크리스트
date: 2026-12-04
issue: Issue1
plan: _doc_work/plan/rest_kafka_s3_plan.md
arch: _doc_arch/rest_kafka_s3.md
---
# REST → Kafka → S3 Task

## 1. 결정 확정
- [ ] 적재 포맷 (JSON Lines / Parquet)
- [ ] 실행 방식 (상시 프로세스 / Airflow DAG)
- [ ] HWM 저장 위치 (로컬 파일 / S3 / Kafka)
- [ ] lookback 길이
- [ ] 토픽 이름, S3 prefix
- [ ] 위 결정을 `_doc_arch/rest_kafka_s3.md` 결정사항 표에 기록

## 2. 환경 준비
- [ ] `~/restServer/start.sh` 로 소스 서버 기동, `status.sh` 확인
- [ ] `GET /api/v1/readings` · `/changes` 응답 확인 (페이지·필드 구조 메모)
- [ ] Kafka `127.0.0.1:9092` 접속 확인
- [ ] S3 전용 prefix 쓰기·읽기·삭제 권한 확인
- [ ] Python 가상환경, 의존성(`requirements.txt`) 구성

## 3. Kafka 토픽
- [ ] 토픽 생성 (파티션·보존 기간 결정)
- [ ] 테스트 메시지 produce/consume 확인

## 4. producer — 초기 적재
- [ ] 전량 목록 페이지 순회 → Kafka 발행 (key = `id`)
- [ ] 429·5xx 지수 backoff 재시도, 요청 타임아웃
- [ ] 초기 적재 완료 시 HWM `(updated_at, id)` 저장

## 5. consumer — S3 적재
- [ ] 건수 / 시간 단위 배치 → S3 객체 쓰기
- [ ] S3 쓰기 성공 후 offset commit
- [ ] 객체 경로 규칙 (`dt=YYYY-MM-DD/...`) 적용

## 6. 초기 적재 검증
- [ ] 소스 전량 건수 = S3 적재 건수 (중복 제거 후)
- [ ] 샘플 레코드 필드 값 대조

## 7. producer — 증분 모드
- [ ] HWM 읽기 → `/changes` 를 lookback 겹침 구간으로 조회
- [ ] 소프트 삭제 레코드 발행
- [ ] 주기 실행 루프 (또는 DAG)
- [ ] HWM 갱신

## 8. 증분 검증
- [ ] 변경 레코드의 최신 `updated_at` 이 S3 에 반영
- [ ] 삭제 레코드 (`is_deleted`) 반영
- [ ] 지연 도착 레코드 수집 (`late_seconds` 로 재현)
- [ ] producer·consumer 중간 종료 후 재시작 → 누락 없음
- [ ] 장애 주입(429·5xx·지연) 상태에서 완주

## 9. (선택) Airflow DAG
- [ ] DAG 작성, 주기 설정
- [ ] Airflow 에서 수동 실행 → 성공 확인

## 10. 마무리
- [ ] 재실행·전량 재적재 절차 문서화
- [ ] `_doc_work/report/rest_kafka_s3_issue1_report.md` 작성
- [ ] GitHub #2 정리, Issue1 `✅ 완료` 이동
