# Denannu

![스크린샷 2025-01-06 오후 2 48 13](https://github.com/user-attachments/assets/ca72ef7e-fd40-4442-bb21-997df0c0894e)


🎋 개발자들의 이야기가 자라나는 곳, 데난누

누구나 쉽게 기술 블로그를 공유하고, 최신 개발 트렌드와 인사이트를 발견하는 공간


# 리팩토링 계획

### BE

- 쿼리 튜닝 : 검색 최적화 → 인덱싱 과정&실행 계획 확인 하고 실행 시간 줄여보기
- api latency 최적화
- 모니터링 시스템 만들기
- 스트레스 테스트
- 자동 완성 검색 → els 도입(예정)

### FE

- Tanstack Query : 선언적 데이터 캐싱 전략 & staleTime/cacheTime 설정
- React Server Components를 활용한 렌더링 최적화
- E2E 테스트