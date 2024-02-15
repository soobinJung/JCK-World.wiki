

# Package 구조
도메인 기반 설계(Domain-Driven Design, DDD)의 접근 방식으로 체계적인 패키지 구조를 사용하여 각기 다른 책임과 기능을 분리합니다. 

```

com.jck.world
├── api
│   ├── common - 전역적으로 사용되는 유틸리티를 관리
│   ├── login - 인증 관련 로직을 관리
│   ├── examination
│   │   ├── code
│   │   ├── controller 
│   |   │   ├── res
│   |   │   ├── req
│   │   ├── domain 
│   │   ├── dto 
│   │   ├── repository 
│   │   └── service  
│   ├── question 
│   │   ├── code
│   │   ├── controller 
│   |   │   ├── res
│   |   │   ├── req
│   │   ├── domain 
│   │   ├── dto 
│   │   ├── repository 
│   │   └── service   
│   ├── ...
└── WorldApplication  

```

# 클래스명 명명 규칙
프로젝트의 일관성과 가독성을 유지하기 위해 다음과 같은 클래스명 명명 규칙을 따릅니다.

## 일반 규칙
모든 클래스명은 CamelCase를 사용하여 명명합니다.
클래스 이름은 명확하고 직관적이어야 하며, 그 역할을 쉽게 이해할 수 있도록 해야 합니다.

## 계층별 규칙
#### Controller
컨트롤러 클래스명은 항상 Controller로 끝나야 합니다.
목적이나 관리하는 도메인을 반영하여 명명합니다.

예 : ExaminationController, QuestionController


#### Service
서비스 클래스명은 Service로 끝나야 합니다.
수행하는 비즈니스 로직의 영역을 나타내는 이름을 사용합니다. 

예 : ExaminationService, QuestionService

#### Repository
레포지토리 인터페이스명은 Repository로 끝나야 합니다.
관리하는 도메인 엔티티의 복수형을 사용하여 명명합니다.

예 : ExaminationsRepository, QuestionsRepository

#### Domain
도메인 클래스명은 엔티티를 나타내며, 단수형을 사용합니다.  
복합 엔티티의 경우 구체적인 역할을 반영합니다.

예 : Examination, Question

#### DTO
데이터 전송 객체는 Dto를 접미사로 사용합니다.
관련 도메인과 트랜잭션 유형(요청 또는 응답)을 명시합니다.

예: ExaminationResponseDto, QuestionRequestDto

#### Request and Response Objects
요청 객체는 Req 접두사를, 응답 객체는 Res 접두사를 사용합니다.

예 : ReqQuestion, ResExamination