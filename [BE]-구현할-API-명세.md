- 메인 페이지
    - 카테고리 전체 조회
    - 전체 모각코 목록 조회(마감되지 않은것만 보이기)
        - 모각코 서브타이틀이 필요할것 같다. (메인페이지에서 볼거)
            - 페이지 넘버로 검색
    - 사용자 이미지(유저아이디)
    - 모각코 검색(엔터치고 검색, 화면은 전체 페이지 말고, 모각코 보여주는 부분만 바뀌도록)
        - 타이틀로 검색
        - 해시태그 검색
- 마이페이지
    - 닉네임 디폴트 값 랜덤 생성
    - 닉네임 수정
    - 소개글 수정
    - 나와 관련된 모각코 조회하기
        - 참여예정, 참여중, 참여한 모각코
            - D-day 서버에서 계산
    - 내 프로필 사진 조회
    - 파일 업로드 제한
        - 이미지  크기, 파일 타입(프론트에서도 하고, 서버에서도 한다.)
- 모각코 생성
    - 모각코 상세 정보 입력
    - 카테고리 조회
    - 임시저장
        - 필수 X
    - 모각코 수정
        - 수정은 가능 하지만, 1명이라도 참여하면 수정 불가능
- 모각코 상세
    - 모각코 상세 정보를 ID 별로 불러온다.
    - 댓글 불러오기
- 로그인 페이지
    - 로그인 처리

---

<br><br>

# Member - 김주아

| 기능 | URL | METHOD |
| --- | --- | --- |
| 사용자 정보 조회 | /api/member | GET |
| 사용자 정보 수정 | /api/member | PUT |
| 나와 관련있는 모각코 일정 조회 | /api/member/mogakos | GET |

- PUT, PATCH : 초기에는 Restful하게 PUT 메서드로 수정 API를 설계하고 이후 필요 시 PATCH 메서드로 수정 API 추가
- 신규 사용자는 최초 로그인 과정에서 생성된다.

<br><br>

### 자신의 정보를 조회하는 URL을 좀 더 개선해본 API

- 나의 사용자 정보와 다른 사용자의 정보를 조회하는 경우가 다른 URL로 요청되어야 할 경우가 있을 수 있다.
- 나와 관련된 정보 리소스에 대한 경우 최상위 리소스 계층으로 `me`를 사용한다.

| 기능 | URL | METHOD |
| --- | --- | --- |
| 다른 사용자 정보 조회 | /api/members/{member_id} | GET |
| 나의 사용자 정보 조회 | /api/me | GET |
| 나의 사용자 정보 수정 | /api/me | PUT |
| 나와 관련있는 모각코 일정 조회 | /api/me/mogakos | GET |

<br><br>

# Mogako - 문제웅

| 기능 | URL | METHOD |
| --- | --- | --- |
| 모각코 일정 전체 조회 | /api/mogakos | GET |
| 단일 모각코 정보 상세 조회 | /api/mogakos/{mogako_id} | GET |
| 단일 모각코 정보 수정 | /api/mogakos/{mogako_id} | PUT |
| 신규 모각코 생성 | /api/mogakos/create | POST |

- 쿼리 파라미터로 API 구분이 가능한가? (나와 관련있는 모각코 일정 조회, /api/mogakos?memberId=1)

# Category - 박은지

| 기능 | URL | METHOD |
| --- | --- | --- |
| 카테고리 전체 조회 | /api/categories | GET |
- 카테고리, 해시태그 분리
- 카테고리는 모각코 별 1개 설정 가능
- 해시태그는 사용자 임의로 여러 개 추가 가능
- 모각코에 대한 카테고리 필터링 검색은 /api/mogakos API 에서 쿼리 파라미터로 필터링

# Contents (Comment, SavedFile) - 조수빈

| 기능 | URL | METHOD |
| --- | --- | --- |
| 신규 댓글 생성 | /api/mogakos/{mogako_id}/comments/create | POST |
| 댓글 조회 | /api/mogakos/{mogako_id}/comments | GET |
| 파일 업로드 | /api/mogakos/{mogako_id}/files/upload | POST |
| 파일 정보 조회 | /api/mogakos/{mogako_id}/files | GET |

# Participant

| 기능 | URL | METHOD |
| --- | --- | --- |
|  |  |  |
|  |  |  |


<br><br>

스웨거 ⇒ controller단 정의

각자 맡은 부분에 대한 Controller와 Dto를 통해 API 명세



