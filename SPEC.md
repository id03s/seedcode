# [Spec] 전주 체류형 관광 활성화를 위한 데이터 플랫폼 기술 명세서

**프로젝트명:** Stay Jeonju (1조 시드코드)
**문서 성격:** System Technical Specification
**최종 수정일:** 2026. 02. 03.

---

## 1. 시스템 아키텍처 (System Architecture)

본 시스템은 실시간 데이터 처리와 높은 확장성을 위해 **Hybrid Cloud 기반의 SaaS 모델**을 채택합니다.

### 1.1. 계층별 구조
* **Data Collection Layer (Edge):** - 전주 주요 진입로 및 한옥마을 인근 IoT 지능형 CCTV, 차량 검지기(VDS) 연동
    - 공공데이터 API (전주시 주차장 정보, 한국도로교통공단 사고 통계) 수집
* **Data Processing Layer (Cloud):** - Kafka 기반 실시간 데이터 스트리밍 처리
    - Apache Spark를 활용한 대용량 교통/소비 데이터 배치 분석
* **Service Layer (App/Web):** - 관광객용 React Native 기반 모바일 앱
    - 지자체 관리자용 대시보드 (React/D3.js)

---

## 2. 데이터 명세 (Data Specification)

### 2.1. 수집 데이터 항목
| 데이터명 | 출처 | 형태 | 수집 주기 | 활용 목적 |
| :--- | :--- | :--- | :--- | :--- |
| 실시간 교통량 | IoT VDS 센서 | JSON/Streaming | 1분 | 도로 정체 예측 및 주차 유도 |
| 사고 이력 데이터 | 도로교통공단 | CSV/Static | 월간 | 사고 다발 구간 안전 경고 |
| 공영주차장 현황 | 전주 공공데이터 | API | 실시간 | 가용 주차면 확인 및 다이나믹 프라이싱 |
| 상권 매출 데이터 | 카드사/지역화폐 | CSV/Batch | 일간 | 체류 시간에 따른 경제 효과 분석 |

### 2.2. 데이터 스키마 (주요 항목)
- **Parking_Event:** `parking_id`, `total_space`, `available_space`, `current_fee`, `timestamp`
- **Traffic_Status:** `road_id`, `vehicle_count`, `average_speed`, `congestion_level`

---

## 3. 핵심 알고리즘 기술 명세

### 3.1. 교통 정체 및 주차 수요 예측 모델
- **모델:** LSTM (Long Short-Term Memory) 기반 시계열 예측
- **입력 데이터:** 과거 시간대별 차량 진입량, 요일, 기상 정보, 이벤트 유무
- **출력:** 향후 30분~1시간 내 주차장 만차 예상 시점 및 정체 지수

### 3.2. Stay-Link 할인 엔진
- **로직:** `(방문객 위치 데이터 + 지역 상점 결제 내역) AND (체류 시간 > 4시간)` 조건 충족 시 주차 요금 감면 API 호출

---

## 4. 기술 스택 (Tech Stack Summary)

- **Cloud Infrastructure:** Kakao Cloud (Virtual Private Cloud, Object Storage)
- **Database:** PostgreSQL (Relation), Redis (Caching)
- **AI/ML:** Python 3.10, TensorFlow 2.x, Scikit-learn
- **Backend:** Node.js (NestJS) / FastAPI
- **Frontend:** React, Tailwind CSS

---

## 5. 보안 및 성능 요구사항

* **보안:** 모든 API 통신은 HTTPS TLS 1.3 암호화 적용, OAuth 2.0 기반 사용자 인증.
* **동시성:** 주말 피크 타임 기준 동시 접속자 50,000명 이상 처리 가능하도록 Auto-scaling 구성.
* **가용성:** 서비스 가용성 99.9% 보장 (Multi-AZ 배포).
