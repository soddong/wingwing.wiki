# 🌟 Welcome to the WingWing wiki!

## 1. 소개
**WingWing**은 드론을 활용하여 안전한 귀가를 지원하는 서비스입니다.  
사용자를 실시간으로 탐지하고, 위험 상황을 모니터링하며, 비상 시 자동으로 신고 및 경고음을 작동시켜 사용자의 안전한 귀가를 돕습니다. 

WingWing은 드론을 통해 사용자를 추적하며, 워치 및 모바일 애플리케이션을 통해 사용자와 보호자가 드론과 상호작용 합니다.

---

## 2. 역할

| 카테고리    | 기능                  | 설명                                                         |
|-------------|-----------------------|--------------------------------------------------------------|
| **Architect** | 로컬 서버 구축      | 드론과의 데이터 송수신 및 판단 로직을 처리하기 위한 로컬 서버 환경 구성            |
|  | 외부 실시간 데이터 통신 설계 | 드론-앱 간 실시간 데이터 통신을 위한 WebSocket 설계 및 최적화 |
|  | 내부 데이터 흐름 설계        | 내부 프로세스 간 통신(ZMQ)을 활용하여 데이터 흐름을 안정적으로 관리 |
| **Decision**     | 비명 분석 알고리즘 구현       | 주파수, dB기반의 비명 소리를 분석하는 알고리즘 구현 |
|    | 위험 판단 및 알림 전달          | 소음 분석, 심박수 데이터, 이미지 데이터를 기반(가중치)으로 감지된 위험 상황을 앱에 전달 |
|     | 사용자 위치 데이터 보정     | 사용자 위치 데이터를 수신하여 칼만 필터를 통해 위치를 보정 |
| **Drone Control** | 드론 방향 제어       | Stick을 통한 드론 방향 제어 구현 |
| | RTH(Return-To-Home) 기능 구현 | 드론이 비상 상황이나 명령에 따라 사용자의 위치로 자동 복귀하는 기능 구현 |

---

## 4. 구현 기록
* [실시간 데이터 통신 설계 (feat. WebSocket)](https://github.com/soddong/wingwing/wiki/%EC%8B%A4%EC%8B%9C%EA%B0%84-%EB%8D%B0%EC%9D%B4%ED%84%%ED%86%B5%EC%8B%A0-%EC%84%A4%EA%B3%wing/wiki/%EC%9C%84%ED%97%98-%ED%8C%90%EB%8B%A8-%EB%B0%8F-%EA%B2%BD%EA%B3%A0-%EC%8B%9C%EC%8A%A4%ED%85%9C) [작성전]
* [로컬 서버 설계 및 구현](https://github.com/soddong/wingwing/wiki/%EB%A1%9C%EC%BB%AC-%EC%84%9C%EB%B2%84-%EC%84%A4%EA%B3%84-%EB%B0%8F-%EA%B5%AC%ED%98%84) [작성전]
* [드론 제어](https://github.com/soddong/wingwing/wiki/%EB%A1%9C%EC%BB%AC-%EC%84%9C%EB%B2%84-%EC%84%A4%EA%B3%84-%EB%B0%8F-%EA%B5%AC%ED%98%84) [작성전]
* [비명 판단](https://github.com/soddong/wingwing/wiki/%EB%A1%9C%EC%BB%AC-%EC%84%9C%EB%B2%84-%EC%84%A4%EA%B3%84-%EB%B0%8F-%EA%B5%AC%ED%98%84) [작성전]
