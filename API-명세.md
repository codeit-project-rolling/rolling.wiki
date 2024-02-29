> # 실습용 API 호스트
> ```
> https://rolling-api.vercel.app/
> ```

> # 기수/팀 별 루트 URL
> ```
> `https://rolling-api.vercel.app/{기수}-{팀}/`
> ```

> 롤링 API는 URL에 포함되는 기수와 팀 번호를 통해 구분합니다. 기수와 팀 번호는 도메인 바로 뒤 경로에 `/{기수}-{팀}/` 형태로 추가됩니다. 예를 들어 0기 3팀이면 `https://rolling-api.vercel.app/0-3/` 이렇게 시작하는 URL을 사용해야 다른 팀들과 구분됩니다. 팀/기수별 기본 URL 뒤에 아래 엔드포인트들을 추가해서 리퀘스트를 보내주세요.

> # 1. 대상 (Recipient)

> 게시판에 등록하는 롤링 페이퍼 대상 데이터를 저장합니다.

> ## 객체
> - `id`: integer  
> 롤링 페이퍼 대상 객체에 대한 고유 식별자.
> - `name`: string  
> 롤링 페이퍼 대상의 이름.
> - `backgroundColor`: string (“beige” | “purple” | “blue” | “green”)  
> 롤링 페이퍼 대상 게시글이 사용할 배경색. “beige” | “purple” | “blue” | “green” 중 하나의 값을 사용해야 합니다.
> - `backgroundImageURL`: string  
> 롤링 페이퍼 대상 게시글이 사용할 배경 사진에 대한 URL.
> - `messageCount`: integer  
> 롤링 페이퍼 대상에 달린 총 메세지 수.
> - `recentMessages`: message[]  
> 롤링 페이퍼 대상에 대한 가장 최신 메세지 3개.
> - `reactionCount`: integer 😁  
> 롤링 페이퍼 대상에 달린 리액션 총 수.
> - `topReactions`: reaction   
> 롤링 페이퍼 대상에 가장 많이 달린 리액션 3개.
> - `createdAt`: string  
> 객체가 생성된 시점.

> ### 예시
> ```json
> {
>   "id": 2,
>   "name": "강영훈",
>   "backgroundColor": "green",
>   "backgroundImageURL": null,
>   "createdAt": "2023-10-26T13:19:31.401765Z",
>   "messageCount": 3,
>   "recentMessages": [
>     {
>       "id": 32,
>       "recipientId": 2,
>       "sender": "김하은",
>       "profileImageURL": "https://fastly.picsum.photos/id/311/200/200.jpg?hmac=CHiYGYQ3Xpesshw5eYWH7U0Kyl9zMTZLQuRDU4OtyH8",
>       "relationship": "가족",
>       "content": "열심히 일하는 모습 멋있습니다.",
>       "font": "Pretendard",
>       "createdAt": "2023-11-01T08:05:25.399056Z"
>     },
>     ...
>   ],
>   "reactionCount": 48,
>   "topReactions": [
>     ...
>   ]
> }
> ```

> ## 엔드포인트
> ```
> POST   /recipients/
> GET    /recipients/
> GET    /recipients/{recipientId}/
> DELETE /recipients/{recipientId}/
> ```

> ## 롤링 페이퍼 대상 생성
> ### 엔드포인트
> - `POST /recipients/`

> ### 바디 파라미터
> - `name`: string required  
> 롤링 페이퍼 대상의 이름.
> - `backgroundColor`: string required  
> 롤링 페이퍼 대상 게시글이 사용할 배경색. “beige” | “purple” | “blue” | “green” 중 하나의 값을 사용해야 합니다.

> ### 리퀘스트 예시
> ```
> POST https://rolling-api.vercel.app/0-3/recipients/
> Content-Type: application/json

> {
> 	"name": "강영훈",
>   "backgroundColor": "purple"
> }
> ```

> ### 리스폰스
> 객체 생성 성공할 시, 201 상태 코드와 함께 롤링 페이퍼 대상 객체가 리스폰스 바디로 리턴됩니다. 실패 시, 적절한 에러 상태 코드와 메세지가 리턴됩니다.

> #### 성공 리스폰스 바디 예시
> ```json
> {
>   "id": 13,
>   "name": "강영훈",
>   "backgroundColor": "purple",
>   "backgroundImageURL": null,
>   "createdAt": "2023-11-01T08:00:09.135025Z",
>   "messageCount": 0,
>   "recentMessages": [],
>   "reactionCount": 0,
>   "topReactions": []
> }
> ```

> ## 롤링 페이퍼 대상 목록 조회
> ### 엔드포인트
> - `GET  /recipients/`

> ### 쿼리(Query) 파라미터
> - `limit`: integer  
> 리턴받기 원하는 질문 대상 객체 수. 값을 전달하지 않으면 8개의 객체가 리턴됩니다.
> - `offset`: integer  
> 가장 앞 객체부터 건너뛰고 싶은 객체 수. 값을 전달하지 않으면 건너뛰지 않습니다.
> - `sort`: string (”like”)  
> 객체 목록 정렬 기준. "like" 를 전달하면 목록이 총 리액션 수 (reactionCount) 순서대로 목록이 정렬돼서 리턴됩니다. 값을 전달하지 않으면 최신순으로 정렬됩니다.

> ### 리퀘스트 예시
> ```
> GET https://rolling-api.vercel.app/0-3/recipients/?limit=2&offset=1&sort=like
> ```

> ### 리스폰스
> 유효한 파라미터를 보냈을 시, 200 상태 코드와 함께 롤링 페이퍼 대상 객체 목록과 메타 데이터가 바디로 리턴됩니다. 실패 시, 적절한 에러 상태 코드와 메세지가 리턴됩니다.

> #### 성공 리스폰스 바디 예시
> ```json
> {
>   "count": 5,
>   "next": "https://rolling-api.vercel.app/0-3/recipients/?limit=3&offset=4&sort=like",
>   "previous": "https://rolling-api.vercel.app/0-3/recipients/?limit=3&sort=like",
>   "results": [
>     ...
>   ]
> }
> ```

> ## 롤링 페이퍼 대상 조회
> ### 엔드포인트
> - `GET /recipients/{recipientId}/`

> ### 리턴 내용
> 유효한 URL 파라미터를 제공했을 시, 200 상태 코드와 함께 바디에 롤링 페이퍼 대상 객체가 리턴됩니다. 실패 시, 적절한 에러 상태 코드와 메세지가 리턴됩니다.

> #### 성공 리스폰스 바디 예시
> ```json
> {
>   "id": 2,
>   "name": "강영훈",
>   "backgroundColor": "green",
>   "backgroundImageURL": null,
>   "createdAt": "2023-10-26T13:19:31.401765Z",
>   "messageCount": 3,
>   "recentMessages": [
>     ...
>   ],
>   "reactionCount": 48,
>   "topReactions": [
>     ...
>   ]
> }
> ```

> ## 롤링 페이퍼 대상 삭제
> ### 엔드포인트
> - `DELETE /recipientId/{recipientId}/`

> ### 리턴 내용
> 유효한 URL 파라미터를 제공했을 시, 204 상태 코드가 리턴됩니다. 바디에는 아무 데이터가 리턴되지 않습니다. 실패 시, 적절한 에러 상태 코드와 메세지가 리턴됩니다.

> # 2. 메세지 (Message

> )
> 롤링 페이퍼 대상에게 남기는 메세지 데이터를 저장합니다.

> ## 객체
> - `id`: integer  
> 객체에 대한 고유 식별자.
> - `recipientId`: integer  
> 롤링 페이퍼 대상 객체에 대한 고유 식별자. “누구”에 대한 메세지인지를 저장합니다.
> - `sender`: string  
> 메세지를 남긴 사람의 이름.
> - `profileImageURL`: string  
> 메세지가 사용할 프로필 사진에 대한 URL.
> - `relationship`: string (”친구” | “지인” | “동료” | “가족”)  
> 롤링 페이퍼 대상과 메세지를 남기는 사람 사이 관계. ”친구” | “지인” | “동료” | “가족” 중 하나의 값이어야 합니다.
> - `content`: string  
> 메세지 내용.
> - `font`: string ("Noto Sans” | "Pretendard” | "나눔명조” | "나눔손글씨 손편지체”)  
> 메세지가 사용할 폰트. "Noto Sans” | "Pretendard” | "나눔명조” | "나눔손글씨 손편지체” 중 하나의 값이어야 합니다.
> - `createdAt`: string  
> 객체가 생성된 시점.

> ### 예시
> ```json
> {
> 	"id": 32,
> 	"recipientId": 2,
> 	"sender": "김하은",
> 	"profileImageURL": "https://fastly.picsum.photos/id/311/200/200.jpg?hmac=CHiYGYQ3Xpesshw5eYWH7U0Kyl9zMTZLQuRDU4OtyH8",
> 	"relationship": "가족",
> 	"content": "열심히 일하는 모습 멋있습니다.",
> 	"font": "Pretendard",
>   "createdAt": "2023-11-01T08:05:25.399056Z"
> }
> ```

> ## 엔드포인트
> ```
> POST   /recipients/{recipientId}/messages/
> GET    /recipients/{recipientId}/messages/
> DELETE /messages/{messageId}/
> ```

> ### 대상에게 보내는 메세지 생성
> #### 엔드포인트
> - `POST /recipients/{recipientId}/messages/`

> #### 바디 파라미터
> - `sender`: string required  
> 메세지를 남긴 사람의 이름.
> - `profileImageURL`: string required  
> 메세지가 사용할 프로필 사진에 대한 URL.
> - `relationship`: string (”친구” | “지인” | “동료” | “가족”) required  
> 롤링 페이퍼 대상과 메세지를 남기는 사람 사이 관계. ”친구” | “지인” | “동료” | “가족” 중 하나의 값이어야 합니다.
> - `content`: string required  
> 메세지 내용.
> - `font`: string ("Noto Sans” | "Pretendard” | "나눔명조” | "나눔손글씨 손편지체”) required  
> 메세지가 사용할 폰트. "Noto Sans” | "Pretendard” | "나눔명조” | "나눔손글씨 손편지체” 중 하나의 값이어야 합니다.

> #### 리퀘스트 예시
> ```
> POST https://rolling-api.vercel.app/0-3/recipients/2/messages/
> Content-Type: application/json

> {
>     "sender": "김하은",
>     "relationship": "가족",
>     "content": "열심히 일하는 모습 멋있습니다.",
>     "font": "Pretendard",
>     "profileImageURL": "https://fastly.picsum.photos/id/311/200/200.jpg?hmac=CHiYGYQ3Xpesshw5eYWH7U0Kyl9zMTZLQuRDU4OtyH8"


> }
> ```

> #### 리턴 내용
> 유효한 URL 파라미터를 제공했을 시, 201 상태 코드와 함께 바디에는 새롭게 생성된 메세지 객체가 리턴됩니다. 실패 시, 적절한 에러 상태 코드와 메세지가 리턴됩니다.

> ### 성공 리스폰스 바디 예시
> ```json
> {
>   "id": 32,
>   "recipientId": 2,
>   "sender": "김하은",
>   "profileImageURL": "https://fastly.picsum.photos/id/311/200/200.jpg?hmac=CHiYGYQ3Xpesshw5eYWH7U0Kyl9zMTZLQuRDU4OtyH8",
>   "relationship": "가족",
>   "content": "열심히 일하는 모습 멋있습니다.",
>   "font": "Pretendard",
>   "createdAt": "2023-11-01T08:33:02.124377Z"
> }
> ```

> ### 대상에게 보낸 메세지 목록 조회
> #### 엔드포인트
> - `GET /recipients/{recipientId}/messages/`

> #### 쿼리(Query) 파라미터
> - `limit`: integer  
> 리턴받기 원하는 질문 대상 객체 수. 값을 전달하지 않으면 8개의 객체가 리턴됩니다.
> - `offset`: integer  
> 가장 앞 객체부터 건너뛰고 싶은 객체 수. 값을 전달하지 않으면 건너뛰지 않습니다.

> #### 리퀘스트 예시
> ```
> GET https://rolling-api.vercel.app/0-3/recipients/2/messages/?limit=3&offset=1
> ```

> #### 리스폰스
> 유효한 파라미터를 보냈을 시, 200 상태 코드와 함께 메세지 객체 목록과 메타 데이터가 바디로 리턴됩니다. 실패 시, 적절한 에러 상태 코드와 메세지가 리턴됩니다.

> ### 성공 리스폰스 바디 예시
> ```json
> {
>   "count": 4,
>   "next": null,
>   "previous": "https://rolling-api.vercel.app/0-3/recipients/2/messages/?limit=3",
>   "results": [
>     ...
>   ]
> }
> ```

> ### 메세지 삭제
> #### 엔드포인트
> - `DELETE /messages/{messageId}/`

> #### 리턴 내용
> 유효한 URL 파라미터를 제공했을 시, 204 상태 코드가 리턴됩니다. 바디에는 아무 데이터가 리턴되지 않습니다. 실패 시, 적절한 에러 상태 코드와 메세지가 리턴됩니다.

> # 3. 리액션 (Reaction)
> 롤링 페이퍼 객체에 대한 리액션 데이터를 저장합니다.

> ## 객체
> - `id`: integer  
> 답변 객체에 대한 고유 식별자.
> - `recipientId`: integer  
> 롤링 페이퍼 대상 객체에 대한 고유 식별자. 어떤 대상에 대한 리액션인지를 저장합니다.
> - `emoji`: string  
> 이모지 이름.
> - `count`: integer  
> 총 받은 리액션 수.

> ### 예시
> ```json
> {
> 	"id": 24,
> 	"recipient_id": 2,
> 	"emoji": "😍",
> 	"count": 15
> }
> ```

> ## 엔드포인트
> ```
> POST   /recipients/{recipient_id}/reactions/
> GET    /recipients/{recipient_id}/reactions/
> ```

> ### 대상에게 리액션 달기
> #### 엔드포인트
> - `POST /recipients/{recipient_id}/reactions/`

> #### 바디 파라미터
> - `emoji`: string required  
> 이모지 이름.
> - `type`:  string (”increase” | “decrease”) required  
> 이모지 개수를 늘릴 건지 줄일 건지. ”increase” | “decrease” 중 하나의 값이어야 합니다.

> #### 리퀘스트 예시
> ```
> POST

>  https://rolling-api.vercel.app/0-3/recipients/2/reactions/
> Content-Type: application/json

> {
>     "emoji": "🥰",
>     "type": "increase"
> }
> ```

> #### 리턴 내용
> 유효한 URL 파라미터를 제공했을 시, 201 상태 코드와 함께 바디에는 새롭게 생성된 답변 객체가 리턴됩니다. 실패 시, 적절한 에러 상태 코드와 메세지가 리턴됩니다.

> ### 성공 리스폰스 바디 예시
> ```json
> {
> 	"id": 24,
> 	"recipient_id": 2,
>   "emoji": "🥰",
>   "count": 8
> }
> ```

> ### 대상에게 단 리액션 조회
> #### 엔드포인트
> - `GET /recipients/{recipient_id}/reactions/`

> #### 쿼리(Query) 파라미터
> - `limit`: integer  
> 리턴받기 원하는 질문 대상 객체 수. 값을 전달하지 않으면 8개의 객체가 리턴됩니다.
> - `offset`: integer  
> 가장 앞 객체부터 건너뛰고 싶은 객체 수. 값을 전달하지 않으면 건너뛰지 않습니다.

> #### 리퀘스트 예시
> ```
> GET https://rolling-api.vercel.app/0-3/recipients/2/reactions/?limit=2&offset=3
> ```

> #### 리턴 내용
> 유효한 파라미터를 보냈을 시, 200 상태 코드와 함께 메세지 객체 목록과 메타 데이터가 바디로 리턴됩니다. 실패 시, 적절한 에러 상태 코드와 메세지가 리턴됩니다.

> ### 성공 리스폰스 바디 예시
> ```json
> {
>   "count": 5,
>   "next": null,
>   "previous": "https://rolling-api.vercel.app/0-3/recipients/2/reactions/?limit=2&offset=1",
>   "results": [
>     ...
>   ]
> }
> ```