# AI 수요 예측 기반 배합사료 스마트 유통·재고관리

배합사료 유통 과정의 공급 제한, Lot, 재고와 출고 업무를 관리하는 Spring Boot + React 시스템입니다. 이 저장소에는 업무 Backend와 Frontend가 포함됩니다.

조회형 Python AI Agent는 별도 저장소 `feed-inventory-ai-agent`로 분리되어 있습니다. AI 화면을 사용하려면 해당 Agent와 Ollama를 함께 실행해야 합니다.

## 기술 스택

### Backend

- Java 21
- Spring Boot 4.1.2
- Spring Data JPA / Hibernate
- Oracle Database 26ai
- Gradle
- WAR / 외부 Tomcat 11

### Frontend

- React 19
- Vite 8
- Axios

### 외부 AI 연동

- Python FastAPI
- Ollama
- `gemma3:4b`

AI Agent 코드는 이 저장소가 아닌 `feed-inventory-ai-agent`에서 관리합니다.

## 주요 기능

- 사업자별 상품과 Lot 조회
- 상품 공급 제한 등록, 사유 변경과 제한 해제
- Lot 공급 제한 등록, 사유 변경과 제한 해제
- Lot별 가용 재고와 재고 이동 내역 조회
- 출고 목록, 상세와 품목 조회
- 상품·Lot 상태, 유통기한, 주문 수량과 가용 재고를 이용한 출고 사전 검증
- 출고 확정과 재고 이동 기록 생성
- 멱등성 키를 이용한 중복 재고 차감 방지
- 단일 JVM 전역 Lock을 이용한 동시 출고·제한 변경 제어
- URL의 `business_id`와 실제 업무 데이터의 사업자 범위 검증
- 별도 Python AI Agent를 통한 조회형 업무 지원

## 시스템 구조

```text
React :5174
 ├─ /api → Spring Boot :8088 → Oracle :1521
 └─ /chat → Python FastAPI :8000
                  ├─ Spring Boot :8088
                  └─ Ollama :11434
```

React의 일반 업무 API는 Vite proxy를 통해 Spring Boot에 연결됩니다. AI 요청은 별도 FastAPI Agent로 전달되며, Agent 역시 Oracle에 직접 접근하지 않고 Spring Boot REST API를 사용합니다.

## Database

기존 Oracle 구조를 변경하지 않고 다음 8개 테이블과 1개 View를 사용합니다.

- `BUSINESSES`
- `PRODUCTS`
- `LOTS`
- `ORDERS`
- `ORDER_ITEMS`
- `SHIPMENTS`
- `SHIPMENT_ITEMS`
- `STOCK_MOVEMENTS`
- `V_STOCK_BALANCES`

`backend/src/main/resources/schema.sql`은 실제 DB 구조를 기록한 참조용 파일이며 애플리케이션에서 자동 실행되지 않습니다.

## 프로젝트 구조

```text
smart-feed-distribution-system/
├─ backend/
│  ├─ src/main/java/kim/boot/ayfinal/
│  ├─ src/main/resources/
│  ├─ build.gradle
│  └─ gradlew.bat
├─ frontend/
│  ├─ src/
│  ├─ package.json
│  └─ vite.config.js
├─ .gitignore
└─ README.md
```

## 실행 조건

- Java 21
- Oracle Database 26ai의 `FREEPDB1`
- Node.js와 npm
- AI 화면 사용 시 별도 Python AI Agent와 Ollama `gemma3:4b`

## Oracle 환경변수

실제 계정과 비밀번호는 소스에 저장하지 않습니다.

```powershell
$env:ORACLE_USERNAME = "<oracle-username>"
$env:ORACLE_PASSWORD = "<oracle-password>"
```

Backend 기본 연결 주소는 `localhost:1521/FREEPDB1`입니다.

## Backend 실행

```powershell
cd backend
.\gradlew.bat bootRun
```

- 기본 포트: `8088`
- JPA DDL 자동 변경: 비활성화
- SQL 초기화: 비활성화

빌드와 WAR 생성:

```powershell
cd backend
.\gradlew.bat clean build
```

생성된 WAR는 외부 Tomcat 11에 배포할 수 있습니다.

## Frontend 실행

```powershell
cd frontend
npm ci
npm run dev -- --host 127.0.0.1
```

- 개발 서버 포트: `5174`
- `/api` 요청 대상: Spring Boot `8088`
- AI 요청 대상: Python FastAPI `8000`

프로덕션 빌드:

```powershell
cd frontend
npm run build
```

## AI 화면 실행 조건

AI 화면은 별도 저장소 `feed-inventory-ai-agent`의 FastAPI 서버가 `8000` 포트에서 실행 중이어야 합니다. Agent가 사용하는 Spring Boot `8088`과 Ollama `11434`도 함께 실행되어야 합니다.

## 설계 범위

- 인증·로그인 기능은 포함하지 않습니다.
- 동시성 제어는 단일 JVM 실행 환경을 대상으로 합니다.
- AI Agent는 조회 및 출고 사전 검증만 수행하며 데이터 변경을 실행하지 않습니다.
