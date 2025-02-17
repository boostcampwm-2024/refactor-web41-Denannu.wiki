# api 명세

## 요청

GET /api/feed/ai/summary

**Param**

feedId: number

## 응답

200 OK

```json
{
  "message": "요약 조회 완료",
  "data": {
    "id": 1,
    "summary": "~~~~~~한 게시글 입니다."
  }
}
```

200 OK [summary FAILED]

```json
{
  "message": "요약 조회 완료",
  "data": {
    "id": 1,
    "summary": "FAILED"
  }
}
```

- ai를 통해 summary를 만들 때 feed 내 데이터는 충분히 많았으나 기타 문제로 인해 유효한 feed summary를 만들지 못한 경우 “FAILED”가 저장되어 있을 예정입니다.

200 OK [feed data is too short]

```json
{
  "message": "요약 조회 완료",
  "data": {
    "id": 1,
    "summary": ""
  }
}
```

- feed 내 데이터(글자 수)가 충분히 많지 않아서 요약할 필요가 없는 feed의 경우 summary에 빈 문자열을 저장해두고 보낼 예정입니다.