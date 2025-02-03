# 문제 상황 발견

기존 검색 쿼리는 pagination의 offset을 skip을 통해 건너뜀을 발견함.

기존의 skip은 건너 뛰어야 할 행이 많을 수록 더 느려짐. 이는 sql에 skip을 효율적으로 하는 방식이 없어서 행을 읽어와서 스캔하는 과정이 선행되어야 하기 때문.

### Postman을 통해 성능 탐색

전체 페이지 수는 20만 페이지로 테스트

1페이지와 15만 페이지의 응답 시간 비교를 통해 문제점을 확인하고자 함.

- 1 페이지
    
    ![image (2)](https://github.com/user-attachments/assets/2eca572c-4e7a-47ac-8088-d26edb0a96b4)


- 15만 페이지
    
    ![image (3)](https://github.com/user-attachments/assets/48934d3d-447d-4d76-8322-78d47ec49cc6)
    

두 테스트 케이스 비교 결과 (7.38s/7.88s) 예상과 달리 큰 차이가 나지 않음을 확인할 수 있었음.

학습 결과 take (=LIMIT) 연산 역시 skip과 마찬가지로 해당 연산과 정렬을 모두 끝마친 후 입력 변수 크기의 데이터를 추출하는 과정을 거침. 즉, 모든 데이터를 순회 후 데이터의 부분을 가져오기 때문에 검색에 해당하는 데이터가 많을 수록 성능이 느림.

** 참고자료

https://stackoverflow.com/questions/54820978/why-skip-and-take-is-taking-longer-time-when-the-record-being-fetched-is-get

# 해결 과정

### where문을 활용한 Cursor 기반 Pagination 적용

검색 시 server가 현재 페이지, 가장 위 feed 데이터(feedId, createAt), 가장 아래 feed 데이터(feedId, createAt)를 포함한 cursor 데이터를 함께 응답함.

이렇게 보낸 cursor 데이터를, client가 page 이동할 때 Query param으로 추가적으로 보내도록 함.

앞 page 인지, 뒤 page 등을 확인 후 이에 따라 cursor 데이터의 feedId와 createAt을 기준으로 where 문을 통해 범위를 제한함.

⇒ 순회 데이터 크기를 크게 줄임으로써 속도를 줄일 수 있었슴

**신경 쓴 부분**

- 현재 페이지와 이동할 페이지의 차이가 1보다 클 경우 skip을 사용하도록 함.
    
    현 서비스 상에서 검색 페이지는 최대 좌우 2페이지까지 이동이 가능하므로 이에 많은 시간을 사용하지 않을 것이라고 판단함.
    
- createAt이 같은 feed 데이터에 대해 데이터 누락이 있을 것을 우려하여 feedId를 추가 cursor 데이터로 지정함.
    
    createAt이 같은 경우, 페이지 이동 방향에 따라 feedId를 2차 비교하도록 함. 이는 feed 테이블이 feedId라는 Primary Key를 사용하여 이에 맞게 오름차순 정렬이 되어있음을 이용함.
    

**적용 후 postman 응답**

- 15만 1 페이지
    
    ![image (4)](https://github.com/user-attachments/assets/a0263526-4fae-4ce1-9f05-83ea8506a831)
    
    ⇒ 5.98s
    

### 한계

- 첫 페이지는 cursor 데이터가 없어서, 전체 데이터 스캔이 되기 때문에 느림.
- 전체 페이지의 양 끝 페이지 검색도 느릴 수 있음
    - 이는 cursor 데이터를 통해 검색어 탐색을 배제할 수 있는 데이터가 적어 탐색 성능 개선이 크지 않을 수 있음.
- 현재 페이지와 거리가 있는 페이지 검색은 느림
    - 이 역시, where문을 통해 제외할 수 있는 데이터가 적어지기 때문에 느림.
    - 현 서비스 기준으론 최대 2페이지의 거리이기 때문에 큰 문제점이 되지는 않음.

⇒ 추가 개선에 대해 고민해볼 필요성이 있음.