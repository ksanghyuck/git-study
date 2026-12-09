# 소개.Blog Service
-----------------
- 블로그 검색과 관련된 서비스를 제공합니다.

# 빌드 결과물
-------------
- [결과물 다운로드](https:www.googl.com)

# 환경 소개
- JAVA 17
- Spring Boot2.7.3
- ...

# module - application
-------------------
- 도메인 엔티티, 입력 포트, 출력 포트, 그리고 서비스 로직이 포함되어 있습니다.
  - `domain`
  - `service`
  - `port/input`


### 사용

> `$ http GET 'http://localhost:8080/api/v1/blogs'`
> 
> 
### 요청

Parameter

| Name | Type | Description | Required|
|------|------|-------------|---------|
| `Keyword` | `String` | 검색 키워드 | O |
| url  |