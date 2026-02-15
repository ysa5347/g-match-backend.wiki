**개발 기간**: 2024.12.23 - 2025.02.07  

<br>

## 달성한 것

### 핵심 기능
- 인포팀 idp 연동 회원가입
- 프로필 생성
- 가중치 기반 매칭 알고리즘
- 양방향 수락/거절
- 연락처 교환 및 재매칭

### 기술 구현
- Django REST Framework API
- MySQL Log-based 설계
- Redis 캐싱 및 대기열
- CI 파이프라인 (GitHub Actions)
- Raspberry Pi K3s 클러스터 배포

<br>

## 향후 계획 및 현황
```
- CD 파이프라인 자동화
이유: Raspberry Pi 메모리/성능 부족  
현재: 수동 배포

- 프로덕션 모니터링
이유: Grafana + Prometheus 실행 불가 (메모리 8GB 한계)  
현재: Docker 로그만 수집

- 매칭 알고리즘 개선 (ML)
이유: 데이터 부족 (20명)  
현재: 정적 가중치 사용

- 실시간 채팅 / 푸시 알림
이유: Phase 2로 연기  
현재: 연락처 직접 공개

```
