---
name: rest_kafka_s3_plan
description: 소스 REST API 의 readings 를 Kafka 를 거쳐 S3 에 적재하는 파이프라인 계획
date: 2026-12-04
issue: Issue1
arch: _doc_arch/rest_kafka_s3.md
---
# REST → Kafka → S3 계획

## 배경
* GitHub [#2](https://github.com/yunskpro/newProject/issues/2) `[설계] rest->kafka->s3 구현` (본문 미작성)
* s09 에 이미 있는 구성 (2026-12-04 확인)

| 구성 | 위치 | 상태 |
| :-- | :-- | :-- |
| 소스 REST | `~/restServer` (tmux `rs`, `:9872`), 명세 `~/scenario/docs/api-spec.md` | 확인 시점에 응답 없음 (`./start.sh` 필요) |
| Kafka | 컨테이너 `kafka` (apache/kafka:3.9.1), `127.0.0.1:9092` | 실행 중 |
| S3 | `s3://de-s09-lake-833558168913/` (역할 `de-s09-host`) | 접근 가능, 기존 prefix 있음 |
| 오케스트레이션 | 컨테이너 `airflow` (apache/airflow:3.1.8), `127.0.0.1:8080` | 실행 중 |

* 소스 API
  * `GET /api/v1/readings`: 전량 목록 (초기 적재)
  * `GET /api/v1/readings/changes`: 변경분 (증분 적재)
  * `GET /api/v1/readings/{id}`: 단건
* 소스 특성 (`restServer/README.md`)
  * HWM 기준은 `(updated_at, id)` 쌍
  * 삭제는 소프트 삭제(`is_deleted`)이며, 변경분 조회에 포함된다
  * 지연 도착이 있어 겹침 구간(lookback)이 필요하다
  * 장애 주입이 켜져 있으면 429·5xx·지연 응답이 온다

## 목표
* 초기 적재: 전량 목록을 Kafka 토픽으로 발행 → S3 에 적재
* 증분 적재: 변경분을 HWM + lookback 으로 반복 수집 → 같은 경로로 적재
* 재시작해도 누락이 없을 것. 중복은 허용하되 `id` + `updated_at` 으로 걸러낼 수 있을 것

## 비목표
* Iceberg 등 테이블 포맷으로 변환
* 운영 배포 (이 서버 밖)

## 설계 (초안, 확정 내용은 arch 문서에 기록)
* producer: REST → Kafka
  * Python 으로 작성
  * 메시지 key = `id` → 같은 레코드는 같은 파티션으로 가서 순서가 보장된다
  * HWM 은 로컬 파일에 저장한다
* topic: `readings` (제안)
* consumer: Kafka → S3
  * 일정 건수 또는 시간 단위로 묶어 S3 객체 하나로 쓴다
  * S3 에 쓴 뒤 offset 을 commit 한다 (at-least-once)
* S3 경로: `s3://de-s09-lake-833558168913/newproject/readings/dt=YYYY-MM-DD/...` (제안)
  * 기존 prefix(`readings/` 등)와 겹치지 않게 별도 prefix 를 쓴다

### 결정할 것
1. 적재 포맷: JSON Lines vs Parquet
2. 실행 방식: 상시 프로세스 vs Airflow DAG 주기 실행
3. HWM 저장 위치: 로컬 파일 vs S3 vs Kafka
4. lookback 길이
5. 토픽 이름, S3 prefix 확정

## 단계
1. 미결 결정 확정 → arch 문서 기록
2. 소스 서버 기동, API 응답 확인
3. Kafka 토픽 생성
4. producer 구현 (초기 적재)
5. consumer 구현 (S3 적재)
6. 초기 적재 end-to-end 검증
7. producer 증분 모드 (HWM + lookback, 재시도·backoff)
8. 증분 검증 (변경·삭제·지연 도착 포함)
9. (선택) Airflow DAG 화
10. Report 작성

## 리스크
| 리스크 | 대응 |
| :-- | :-- |
| 429·5xx·지연 응답 | 지수 backoff 재시도, 요청 타임아웃 |
| 지연 도착 레코드 누락 | lookback 겹침 구간 + 소비 측 중복 제거 키 |
| consumer 중복 적재 (at-least-once) | `id` + `updated_at` 으로 중복 제거 가능하게 저장 |
| 기존 S3 데이터 훼손 | 전용 prefix 만 쓰기 |
| HWM 유실 시 재수집 | 전량 재적재 절차를 문서화 |

## 검증
* 초기 적재
  * 소스 전량 건수와 S3 적재 건수(중복 제거 후)가 일치한다
* 증분
  * 변경·삭제 각각에 대해 최신 `updated_at` 이 S3 에 반영된다
  * 지연 도착 레코드도 수집된다
* 복구
  * producer·consumer 를 중간에 종료했다 재시작해도 누락이 없다
