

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
<br>

# 패키지 간 참조 규칙
프로젝트의 설계 원칙을 준수하고, 각 계층의 책임과 독립성을 유지하기 위해 다음과 같은 패키지 간 참조 규칙을 적용합니다.

## 계층별 참조 규칙
Controller 계층은 Service 계층을 참조할 수 있지만, Repository 계층을 직접 참조할 수 없습니다. 이는 Controller 계층이 비즈니스 로직을 직접 처리하지 않고, Service 계층을 통해 처리하도록 함으로써 MVC 패턴의 원칙을 준수합니다.

Service 계층은 Repository 계층을 참조하여 데이터에 접근하고 비즈니스 로직을 수행할 수 있습니다. 그러나, Service 계층은 Controller 계층을 참조해서는 안 됩니다. 이는 Service 계층이 비즈니스 로직의 실행에만 집중하고, 표현 계층과의 결합을 피하기 위함입니다.

Repository 계층은 데이터의 영속성 관리를 담당하며, Service 계층을 참조해서는 안 됩니다. Repository는 데이터 접근 로직을 캡슐화하고, Service 계층으로부터 독립적이어야 합니다.

<br>

## 객체 간의 의존성 건너뛰기 금지 규칙

![image](https://github.com/soobinJung/JCK-World/assets/66097044/18c6fc5a-808f-4d76-a14d-673e66cc0cc9)

- 파란 화살표 : 참조 가능
- 빨간 화살표 : 참조 불가능 

<br>

Controller 계층은 Repository 계층을 건너뛰어 직접 참조할 수 없습니다. 모든 데이터 접근은 Service 계층을 통해야 하며, 이는 Controller와 Repository 사이의 간접 계층으로 작용합니다. <br>
이러한 참조 규칙은 코드의 재사용성을 높이고, 유지보수를 용이하게 하며, 각 계층의 테스트 가능성을 향상시킵니다.

## 요청 / 응답 객체 관리 규칙
<br>

![image](https://github.com/soobinJung/JCK-World/assets/66097044/b31c381e-542b-432d-8776-e9a1ed98ccbb)
 
<br>
컨트롤러 계층은 사용자의 HTTP 요청을 처리하고, 응답을 구성하기 위해 Response 객체를 생성합니다.<br>
사용자로부터 받은 데이터를 처리하기 위해 컨트롤러 계층은 Request 객체를 생성합니다.<br>

Response 객체와 Request 객체는 오직 컨트롤러 계층에서만 생성되고 관리됩니다. 

<br>

![image](https://github.com/soobinJung/JCK-World/assets/66097044/87fc11ec-5044-4510-b278-55a2131766f8)

<br>
서비스 계층이나 리포지토리 계층에서 이 객체들을 직접 생성하거나 관리하는 것은 아키텍처 원칙에 어긋납니다.<br>
이 규칙은 컨트롤러의 책임을 명확히 하고, 각 계층의 역할을 분리하여 시스템의 유지보수성과 확장성을 향상시키기 위한 것입니다.


<br>

# 클래스명 명명 규칙
프로젝트의 일관성과 가독성을 유지하기 위해 다음과 같은 클래스명 명명 규칙을 따릅니다.

## 일반 규칙
모든 클래스명은 CamelCase를 사용하여 명명합니다.
클래스 이름은 명확하고 직관적이어야 하며, 그 역할을 쉽게 이해할 수 있도록 해야 합니다.

## 계층별 규칙
### Controller
컨트롤러 클래스명은 항상 Controller로 끝나야 합니다.
목적이나 관리하는 도메인을 반영하여 명명합니다.

예 : ExaminationController, QuestionController


### Service
서비스 클래스명은 Service로 끝나야 합니다.
수행하는 비즈니스 로직의 영역을 나타내는 이름을 사용합니다. 

예 : ExaminationService, QuestionService

### Repository
레포지토리 인터페이스명은 Repository로 끝나야 합니다.
관리하는 도메인 엔티티의 복수형을 사용하여 명명합니다.

예 : ExaminationsRepository, QuestionsRepository

### Domain
도메인 클래스명은 엔티티를 나타내며, 단수형을 사용합니다.  
복합 엔티티의 경우 구체적인 역할을 반영합니다.

예 : Examination, Question

### DTO
데이터 전송 객체는 Dto를 접미사로 사용합니다.
관련 도메인과 트랜잭션 유형(요청 또는 응답)을 명시합니다.

예: ExaminationResponseDto, QuestionRequestDto

### Request and Response Objects
요청 객체는 Req 접두사를, 응답 객체는 Res 접두사를 사용합니다.

예 : ReqQuestion, ResExamination