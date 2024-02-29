## API 명세 요약

### **기본 정보**
- **호스트 URL**: `https://rolling-api.vercel.app/`
- **기수/팀 별 루트 URL**: `https://rolling-api.vercel.app/{기수}-{팀}/`

### **대상 (Recipient)**
- **엔드포인트**:
  - `POST /recipients/`: 새로운 롤링 페이퍼 대상 생성
  - `GET /recipients/`: 롤링 페이퍼 대상 목록 조회
  - `GET /recipients/{recipientId}/`: 특정 롤링 페이퍼 대상 조회
  - `DELETE /recipients/{recipientId}/`: 롤링 페이퍼 대상 삭제
- **필드**: `id`, `name`, `backgroundColor`, `backgroundImageURL`, `messageCount`, `recentMessages`, `reactionCount`, `topReactions`, `createdAt`

### **메시지 (Message)**
- **엔드포인트**:
  - `POST /recipients/{recipientId}/messages/`: 대상에게 메시지 생성
  - `GET /recipients/{recipientId}/messages/`: 대상에게 보낸 메시지 목록 조회
  - `DELETE /messages/{messageId}/`: 메시지 삭제
- **필드**: `id`, `recipientId`, `sender`, `profileImageURL`, `relationship`, `content`, `font`, `createdAt`

### **리액션 (Reaction)**
- **엔드포인트**:
  - `POST /recipients/{recipient_id}/reactions/`: 대상에 리액션 달기
  - `GET /recipients/{recipient_id}/reactions/`: 대상에 단 리액션 조회
- **필드**: `id`, `recipientId`, `emoji`, `count`

### **주요 기능**
- **대상 생성 및 관리**: 사용자는 롤링 페이퍼 대상을 생성, 조회, 삭제할 수 있습니다.
- **메시지 관리**: 특정 대상에게 개인화된 메시지를 보내고, 이를 조회하거나 삭제할 수 있습니다.
- **리액션 관리**: 메시지나 대상에 대한 리액션을 추가하거나 조회할 수 있습니다.

각 엔드포인트는 특정 작업을 수행하기 위한 요청 방식과 필요한 파라미터, 그리고 기대되는 응답 형식을 정의합니다. 사용자는 이 정보를 바탕으로 롤링 페이퍼 시스템과 상호작용할 수 있습니다.