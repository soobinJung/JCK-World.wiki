

# Package 구조
이 프로젝트는 도메인 기반 설계(Domain-Driven Design, DDD)의 접근 방식으로 체계적인 패키지 구조를 사용하여 각기 다른 책임과 기능을 분리합니다. 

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