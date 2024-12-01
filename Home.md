# 🌴 Welcome to the i-don-care wiki!
## 1. 소개
아이 돈 케어는 초등학생 자녀의 경제 관념 확립을 돕는 뱅킹 애플리케이션입니다.   
부모와 자녀의 계좌 연동을 통해 용돈 관리부터, 소비 패턴 분석, 저축 목표 설정, 미션과 퀴즈까지 다양한 기능을 제공하여 자녀가 어릴 때부터 경제 관념을 체계적으로 배울 수 있도록 돕습니다. 

## 2. 역할

| 카테고리    | 기능                  | 설명                                                         |
|-------------|-----------------------|--------------------------------------------------------------|
| Architector   | MSA 설계               | Kafka 및 OpenFeign을 이용한 서비스 간 통신, Gateway를 통한 라우팅, Eureka를 사용한 트래픽 관리 |
| Backend   | 통합 회원가입/로그인, 본인 인증 구현    | 휴대전화 번호를 PK로 사용하여, 통합 회원가입/로그인, CoolSMS API를 활용한 본인인증 |
|  | 부모/자녀 관계  | 부모의 요청, 자녀의 응답 상태 관리                 |
|   | 알림 시스템 구현        | 관계 요청, 저축, 퀘스트, 미션 완료 시 알림 제공                       |
| Infra   | CI/CD 환경 구축                                    | CI/CD 환경을 구축하여 자동화된 배포 시스템 구현                         |
|              | 무중단 배포 환경 구축                        | Eureka를 사용하여 Blue/Green 무중단 배포 환경 구축  |
| Security   | End-to-End RSA 암호화       | RSA 기반의 End-to-End 암호화를 구현하여 데이터 전송 보안 강화         |
|| JWT 발급 및 검증    | User 서비스에서 JWT 발급, Gateway에서 검증 |

## 3. 구현 기록
* [MSA 패턴 적용기 (feat. Kafka, Openfeign)](https://github.com/soddong/i-don-care/wiki/%EB%A1%9C%EA%B7%B81.-MSA-%ED%8C%A8%ED%84%B4-%EC%A0%81%EC%9A%A9%EA%B8%B0-(feat.-Kafka,-Openfeign)) [작성중]
* [Gateway 의 역할 1 (feat. Logging)](https://github.com/soddong/i-don-care/wiki/%EB%A1%9C%EA%B7%B82.-Gateway%EC%9D%98-%EC%97%AD%ED%95%A0-1-(feat.-Logging))
* [Gateway의 역할 2 (feat. JWT)](https://github.com/soddong/i-don-care/wiki/%EB%A1%9C%EA%B7%B83.-Gateway%EC%9D%98-%EC%97%AD%ED%95%A0-2-(feat.-JWT))
