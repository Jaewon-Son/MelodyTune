#  Melody Tune

> **사용자 맞춤형 악기점 탐색 · AI 리뷰 키워드 요약 · 매장/상품 관리 웹 플랫폼**

[![Java](https://img.shields.io/badge/Java-17-007396?style=flat-square&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.3-6DB33F?style=flat-square&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-NLP%20Server-000000?style=flat-square&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![H2 Database](https://img.shields.io/badge/H2-Database-004088?style=flat-square)](https://www.h2database.com/)
[![Thymeleaf](https://img.shields.io/badge/Thymeleaf-005F0F?style=flat-square&logo=thymeleaf&logoColor=white)](https://www.thymeleaf.org/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Kakao Maps](https://img.shields.io/badge/Kakao%20Maps-API-FFCD00?style=flat-square&logo=kakao&logoColor=black)](https://apis.map.kakao.com/)

---

## 프로젝트 소개

악기는 온라인 구매보다 **직접 시연해보고 구매하거나, 전문 리페어·셋업을 맡겨야 하는 특성**이 강합니다. 하지만 지역별·악기별 전문 오프라인 매장을 한눈에 찾고, 수많은 리뷰 속에서 매장의 강점(친절도, 수리 실력, 가격대, 주차 여부 등)을 빠르게 파악하기는 쉽지 않습니다.

**Melody Tune**은 이러한 불편함을 해결하기 위해 개발된 웹 서비스입니다.
- **Kakao Maps API**를 기반으로 지역·악기 카테고리·통합 키워드별 악기점을 직관적으로 탐색할 수 있습니다.
- **Python Flask + KoNLPy(Okt)** 기반의 독립 AI 서버가 매장 리뷰를 형태소 분석하여 핵심 키워드 태그로 자동 요약합니다.
- 업체 회원(BUSINESS)은 지도 클릭으로 매장을 직접 등록하고, 판매 악기 상품과 이미지를 관리할 수 있습니다.

---

## 시스템 아키텍처

메인 비즈니스 로직을 담당하는 **Spring Boot 서버**와 한국어 자연어 처리를 담당하는 **Flask AI 서버**를 분리한 구조로 설계했습니다.

```mermaid
flowchart LR
    Client["Client Browser<br/>(HTML/CSS/Vanilla JS, Thymeleaf,<br/>Kakao Maps SDK)"]
    Backend["Spring Boot Server (:8080)<br/>(REST API, JPA, Session Auth)"]
    DB[("H2 Database<br/>(Store, Member, Review, Product)")]
    Storage[("Local File Storage<br/>(product_images/)")]
    AI["Flask AI Server (:5000)<br/>(KoNLPy Okt 형태소 분석)"]

    Client <-->|"HTTP / JSON & HTML"| Backend
    Client <-->|"지도 렌더링 / 마커"| Kakao["Kakao Maps API"]
    Backend <-->|"Spring Data JPA"| DB
    Backend <-->|"MultipartFile 업로드/서빙"| Storage
    Backend -->|"POST /analyze-reviews<br/>(RestTemplate)"| AI
    AI -->|"핵심 키워드 JSON 반환"| Backend
```

---

##  주요 기능

### 1. 지도 기반 악기점 탐색 및 통합 검색
- **현재 위치 및 지역 탐색**: HTML5 Geolocation API로 현재 위치로 지도를 이동하며, 시/도 → 시/군/구 드롭다운을 통해 원하는 지역으로 빠르게 탐색할 수 있습니다.
- **악기 카테고리 필터링**: 5대 카테고리(`기타`, `드럼`, `건반악기`, `관현악기`, `음향장비`) 및 세부 악기별 전문 매장을 필터링합니다.
- **다중 조건 통합 키워드 검색**: JPQL `LEFT JOIN` + `DISTINCT` 쿼리를 통해 **매장명, 주소, 매장 소개, 취급 악기, 판매 상품명**을 한 번의 검색으로 조회합니다.
- **인터랙티브 지도 UI**: 검색 결과 리스트 또는 지도 마커 클릭 시 해당 위치로 자동 포커싱되고 선택 마커가 강조되며, **매장 상세/판매 상품 패널**과 **리뷰/AI 요약 패널**이 동시에 열립니다.

### 2. AI 기반 리뷰 키워드 요약 (NLP)
- **한국어 형태소 분석**: 매장 리뷰 조회 시 Spring Boot가 리뷰 텍스트를 Flask AI 서버(`POST /analyze-reviews`)로 전달하고, KoNLPy `Okt` 분석기(`stem=True`)로 명사·형용사 및 복합 명사(`Noun + Noun`)를 추출합니다.
- **도메인 맞춤 전처리 & 유의어 표준화**:
  - 악기점 리뷰에서 정보 가치가 낮은 공통 단어(`악기`, `기타`, `매장`, `방문` 등)를 불용어(`STOPWORDS`)로 제거합니다.
  - 유사 표현을 표준 태그로 통합(`KEYWORD_MAP`, 예: `친절하다/상냥하다` → `사장님 친절함`, `꼼꼼하다` → `수리 꼼꼼함`, `저렴하다/싸다` → `가격 합리적`)하여 가독성 높은 요약 태그를 생성합니다.
- **장애 격리 (Fallback)**: AI 서버가 응답하지 않거나 오류가 발생하더라도 예외를 격리해 빈 리스트를 반환함으로써, 핵심 기능인 리뷰 목록 및 평점 조회가 중단되지 않도록 설계했습니다.

### 3. 권한 기반 회원 인증 및 업체 매장/상품 관리
- **역할 분리 회원가입 & 인증**: 일반 회원(`USER`)과 업체 회원(`BUSINESS`)으로 구분하여 가입하며, `BCryptPasswordEncoder`로 비밀번호를 암호화하고 `HttpSession`으로 로그인 세션을 관리합니다.
- **지도 클릭 기반 신규 매장 등록**: `BUSINESS` 권한 사용자는 등록 모달에서 지도를 직접 클릭해 위도(`lat`)·경도(`lng`) 좌표를 자동 입력하고 매장을 등록할 수 있습니다.
- **매장 관리 페이지 (`/manage-store`)**:
  - 판매 중인 악기 상품 등록 (이미지 파일 업로드, 실시간 미리보기, `UUID` 접두사를 통한 파일명 충돌 방지)
  - `WebMvcConfig` 리소스 핸들러(`/images/**`)를 통한 업로드 이미지 서빙
  - 세션 사용자와 매장 소유주 일치 여부를 검증한 안전한 상품 삭제

---

##  기술 스택

| 구분 | 기술 |
| :--- | :--- |
| **Backend** | Java 17, Spring Boot 3.2.3, Spring Web, Spring Data JPA |
| **Database** | H2 Database |
| **AI / NLP** | Python 3.11, Flask, KoNLPy (`Okt`) |
| **Frontend** | Thymeleaf, HTML5, CSS3, JavaScript (ES6+), Kakao Maps JavaScript API |

---

##  데이터 모델 (ERD)

```mermaid
erDiagram
    MEMBER ||--o{ STORE : "owns (owner_id)"
    MEMBER ||--o{ REVIEW : "writes (member_id)"
    STORE ||--o{ REVIEW : "has (store_id)"
    STORE ||--o{ PRODUCT : "sells (store_id)"
    STORE ||--o{ STORE_INSTRUMENTS : "handles"

    MEMBER {
        Long id PK
        String email UK
        String password
        String name
        Enum role "USER | BUSINESS"
    }

    STORE {
        Long id PK
        Long owner_id FK
        String name
        String region
        Double lat
        Double lng
        Double average_rating
        Long total_reviews
        String address
        String phone_number
        String operating_hours
        Text description
    }

    STORE_INSTRUMENTS {
        Long store_id FK
        String instruments
    }

    PRODUCT {
        Long id PK
        Long store_id FK
        String name
        Integer price
        String image_url
    }

    REVIEW {
        Long review_id PK
        Long store_id FK
        Long member_id FK
        Double rating
        Lob content
        LocalDateTime created_at
    }
```

---

##  API 명세

### Backend REST API (`:8080`)

| 도메인 | Method | Endpoint | 설명 | 권한 |
| :--- | :---: | :--- | :--- | :---: |
| **인증** | `POST` | `/api/auth/signup` | 회원가입 (`USER` / `BUSINESS` 선택) | 전체 |
| **인증** | `POST` | `/api/auth/login` | 로그인 및 세션 생성 | 전체 |
| **인증** | `POST` | `/api/auth/logout` | 로그아웃 및 세션 무효화 | 전체 |
| **인증** | `GET` | `/api/auth/me` | 현재 로그인 사용자 정보 조회 | 로그인 |
| **악기점** | `GET` | `/api/stores` | 악기점 검색 (`region`, `instrument`, `keyword`) | 전체 |
| **악기점** | `POST` | `/api/stores` | 신규 악기점 등록 | `BUSINESS` |
| **악기점** | `GET` | `/api/stores/{storeId}/detail` | 악기점 상세 정보 및 판매 상품 조회 | 전체 |
| **악기점** | `GET` | `/api/my-store` | 로그인한 업체 회원의 매장 조회 | `BUSINESS` |
| **상품** | `POST` | `/api/stores/{storeId}/products` | 판매 상품 등록 (`multipart/form-data`) | `BUSINESS` |
| **상품** | `DELETE` | `/api/products/{productId}` | 상품 삭제 (소유주 검증) | `BUSINESS` |
| **리뷰** | `GET` | `/api/stores/{storeId}/reviews` | 매장 리뷰 목록, 평균 평점, AI 키워드 요약 조회 | 전체 |
| **리뷰** | `POST` | `/api/stores/{storeId}/reviews` | 리뷰 등록 및 매장 평점 통계 갱신 | 로그인 |

### AI NLP API (`:5000`)

| Method | Endpoint | 요청 예시 | 응답 예시 |
| :---: | :--- | :--- | :--- |
| `POST` | `/analyze-reviews` | `{"texts": ["사장님이 친절하고 수리가 꼼꼼해요", ...]}` | `{"success": true, "keywords": ["사장님 친절함", "수리 꼼꼼함", ...]}` |

---

##  프로젝트 구조

```text
MelodyTune/
├── melodytune/                                # Spring Boot 백엔드 & 프론트엔드
│   ├── pom.xml
│   ├── product_images/                        # 업로드된 악기 상품 이미지 저장 경로
│   └── src/main/
│       ├── java/com/melodytune/backend/
│       │   ├── config/                        # SecurityConfig, WebMvcConfig, DataInitConfig
│       │   ├── controller/                    # ApiController, MainController
│       │   ├── domain/                        # Member, Store, Product, Review, Role
│       │   ├── dto/                           # Request / Response DTO
│       │   ├── repository/                    # JPA Repositories (통합 검색 및 통계 쿼리)
│       │   └── service/                       # AuthService, StoreService, ReviewService
│       └── resources/
│           ├── application.properties
│           ├── static/                        # app.js, style.css, images/
│           └── templates/                     # main.html, login.html, signup.html, manage-store.html
└── melody_ai/                                 # Python Flask AI 리뷰 분석 서버
    ├── analyzer.py                            # KoNLPy(Okt) 키워드 추출 및 API 엔드포인트
    └── requirements.txt
```

---

##  설계 및 구현 포인트

1. **서비스 관심사 분리 & 장애 격리**
   - Java 백엔드와 Python 자연어 처리 서버를 HTTP REST 통신으로 분리해 각 생태계의 강점(Spring Boot의 안정적인 웹/ORM 환경, Python의 KoNLPy 생태계)을 활용했습니다.
   - `ReviewService.getAiSummary()`에서 예외 처리를 적용해 AI 서버 장애가 전체 리뷰 조회 장애로 전파되지 않도록 설계했습니다.
2. **도메인 특화 텍스트 전처리로 요약 정확도 개선**
   - 단순 명사 빈도 추출 시 `악기`, `기타`, `매장` 등 의미 없는 단어가 상위를 차지하는 문제를 해결하기 위해 도메인 불용어 사전을 구축하고, 유의어 통합 맵(`KEYWORD_MAP`)과 형용사 어미 정규화(`~하다` → `~함`)를 적용했습니다.
3. **민감 정보 관리**
   - Kakao Maps API Key를 `spring.profiles.include=secret`으로 분리하고 `.gitignore`에 등록해 저장소에 민감 키가 노출되지 않도록 구성했습니다.
4. **프론트엔드 모듈화**
   - 별도 프레임워크 없이 JavaScript로 `CONFIG`, `AppState`, `DOM`, `MapManager`, `APIService`, `UIManager`, `Controller` 객체 단위로 역할을 분리해 유지보수성을 높였습니다.
