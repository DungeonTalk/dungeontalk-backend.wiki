# **던전톡 AI 서비스 아키텍처**

## **개요**

던전톡 AI 서비스는 Spring Boot 백엔드와 연동되는 독립적인 Python AI 마이크로서비스입니다.

## **아키텍처 다이어그램**

```
┌─────────────────────────────────────────────────────────────────┐
│                    던전톡 시스템 아키텍처                          │
└─────────────────────────────────────────────────────────────────┘

┌──────────────────┐    HTTP API     ┌─────────────────────────────┐
│   Spring Boot    │◄──────────────►│     Python AI Service      │
│   백엔드 서버     │   (Port 8001)   │      (FastAPI)             │
│   (Port 8080)    │                │                             │
└──────────────────┘                └─────────────────────────────┘
         │                                        │
         │                                        │
         ▼                                        ▼
┌──────────────────┐                 ┌─────────────────────────────┐
│   PostgreSQL     │◄────────────────│       RAGEngine             │
│   (dungeondb)    │   pgvector      │   ┌─────────────────────┐   │
│   Port 5432      │   embeddings    │   │   Vector Store      │   │
└──────────────────┘                 │   │   (PGVector)        │   │
                                     │   └─────────────────────┘   │
                                     │   ┌─────────────────────┐   │
                                     │   │   LLM Provider      │   │
                                     │   │   - DeepSeek        │   │
                                     │   │   - Claude (백업)    │   │
                                     │   │   - OpenAI (백업)    │   │
                                     │   └─────────────────────┘   │
                                     │   ┌─────────────────────┐   │
                                     │   │   Embeddings        │   │
                                     │   │   - OpenAI          │   │
                                     │   │   - HuggingFace     │   │
                                     │   └─────────────────────┘   │
                                     └─────────────────────────────┘
                                                  │
                                                  ▼
                                     ┌─────────────────────────────┐
                                     │       Documents             │
                                     │   ┌─────────────────────┐   │
                                     │   │ NPC 정보            │   │
                                     │   │ 세계관 설정         │   │
                                     │   │ 게임 규칙           │   │
                                     │   │ 시나리오            │   │
                                     │   │ 아이템 정보         │   │
                                     │   └─────────────────────┘   │
                                     └─────────────────────────────┘

```

## **컴포넌트 상세**

### **1. Spring Boot 백엔드**

- **역할**: 게임 로직, 사용자 관리, 채팅 시스템
- **포트**: 8080
- **AI 연동**: HTTP API를 통해 Python AI 서비스 호출

### **2. Python AI Service (FastAPI)**

- **역할**: AI 응답 생성 전용 마이크로서비스
- **포트**: 8001
- **주요 기능**:
    - RAG 기반 AI 응답 생성
    - 문서 임베딩 및 벡터 검색
    - 다중 LLM 제공자 지원

### **3. RAGEngine**

- **핵심 컴포넌트**: AI 응답 생성 엔진
- **기능**:
    - 컨텍스트 기반 응답 생성
    - 문서 검색 및 임베딩
    - LLM 프롬프트 최적화

### **4. PostgreSQL + pgvector**

- **역할**: 벡터 데이터베이스
- **스키마**: `dungeontalk_rag`
- **테이블**:
    - `langchain_pg_collection`: 문서 컬렉션
    - `langchain_pg_embedding`: 벡터 임베딩 저장

## **API 엔드포인트**

### **`/ai-response` (POST)**

Spring Boot에서 호출하는 AI 응답 생성 API

**요청 구조**:

```json
{
  "game_id": "string",
  "ai_game_room_id": "string",
  "current_user": "string",
  "current_message": "string",
  "context_messages": [
    {
      "messageType": "USER|AI|SYSTEM",
      "senderNickname": "string",
      "content": "string",
      "turnNumber": 0,
      "messageOrder": 0
    }
  ],
  "turn_number": 0
}

```

**응답 구조**:

```json
{
  "content": "string",
  "response_time": 0,
  "sources": ["string"]
}

```

### **`/upload` (POST)**

문서 업로드 API

### **`/rescan` (POST)**

문서 폴더 재스캔 API

### **`/health` (GET)**

서비스 상태 확인 API

## **환경 설정**

### **LLM 제공자**

- **기본**: DeepSeek (`deepseek-chat`)
- **백업**: Claude (`claude-3-haiku-20240307`)
- **백업**: OpenAI

### **임베딩 모델**

- **원격**: OpenAI (`text-embedding-3-small`)
- **로컬**: HuggingFace (`intfloat/multilingual-e5-large`)

### **데이터베이스**

- **호스트**: localhost:5432
- **데이터베이스**: dungeondb
- **사용자**: root

## **데이터 흐름**

1. **Spring Boot** → HTTP POST `/ai-response` → **Python AI Service**
2. **RAGEngine** → 컨텍스트 분석 → **Vector Store** 검색
3. **Vector Store** → 관련 문서 검색 → **RAGEngine**
4. **RAGEngine** → LLM 호출 → **DeepSeek/Claude/OpenAI**
5. **LLM** → AI 응답 생성 → **RAGEngine**
6. **Python AI Service** → JSON 응답 → **Spring Boot**

## **문서 관리**

### **자동 스캔 대상**

- `documents/` 폴더 내 `.txt`, `.md`, `.csv` 파일
- 파일 변경 감지 (해시 기반)
- 자동 임베딩 및 벡터 저장

### **문서 유형**

- NPC 정보 (`NPC_*.txt`)
- 세계관 설정 (`세계관_*.txt`)
- 게임 규칙 (`규칙_*.txt`)
- 시나리오 (`시나리오_*.txt`)
- 아이템 정보 (`아이템_*.txt`)
- 장소 정보 (`장소_*.txt`)

## **확장성 고려사항**

### **마이크로서비스 분리**

- AI 서비스 독립적 운영 가능
- 수평 확장 지원
- 서비스별 개별 배포 가능

### **다중 LLM 지원**

- 제공자별 장애 대응
- 비용 최적화
- 성능 비교 및 선택

### **벡터 데이터베이스 최적화**

- pgvector 확장 활용
- 인덱스 최적화
- 대용량 문서 처리 지원