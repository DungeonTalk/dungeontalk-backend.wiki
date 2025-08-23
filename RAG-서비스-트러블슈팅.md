# **RAG 서비스 트러블슈팅 - 코드 변경 예시**

## **🚨 문제 1: PostgreSQL 연결 오류 (psycopg2 vs psycopg)**

### **❌ 문제 상황**

```python
# 기존 코드 (main.py)import psycopg2# 오류 발생def _init_db(self):
    conn = psycopg2.connect(self.connection_string)# ModuleNotFoundError
```

**에러 메시지:**

```
ModuleNotFoundError: No module named 'psycopg2'
PostgreSQL connection failed

```

### **✅ 해결 방법**

```python
# 수정된 코드import psycopg# psycopg (v3) 사용def _init_db(self):
    conn = psycopg.connect(self.connection_string)# 정상 작동
```

**pyproject.toml 의존성 추가:**

```toml
# 기존dependencies = [
    "langchain-postgres>=0.0.15",
]

# 수정 후dependencies = [
    "langchain-postgres>=0.0.15",
    "psycopg2-binary>=2.9.10",# 추가"psycopg[binary]>=3.2.9",# 추가
]

```

---

## **🚨 문제 2: pgvector 스키마 접근 오류**

### **❌ 문제 상황**

```python
# 기존 연결 문자열
connection_string = f"{base_connection}?options=-csearch_path%3Ddungeontalk_rag"

```

**에러 메시지:**

```sql
ERROR: operator does not exist: vector <->
ERROR: schema "dungeontalk_rag" not found

```

### **✅ 해결 방법**

```python
# 수정된 연결 문자열 - public 스키마 포함
connection_string = f"{base_connection}?options=-csearch_path%3Ddungeontalk_rag%2Cpublic"

```

**변경 이유:**

- pgvector 연산자(`<->`)는 public 스키마에 설치됨
- dungeontalk_rag 스키마만 참조하면 pgvector 함수 접근 불가
- 두 스키마를 모두 포함해야 정상 작동

---

## **🚨 문제 3: LLM 의존성 누락 오류**

### **❌ 문제 상황**

```python
# main_ai_only.pyfrom langchain_anthropic import ChatAnthropic# ModuleNotFoundErrorfrom langchain_community.document_loaders import TextLoader# ImportError
```

**에러 메시지:**

```
ModuleNotFoundError: No module named 'langchain_anthropic'
ImportError: cannot import name 'TextLoader'

```

### **✅ 해결 방법 1: 의존성 복구**

```toml
# pyproject.toml에 추가dependencies = [
    "langchain-anthropic>=0.3.18",# Claude 지원 복구
]

```

### **✅ 해결 방법 2: TextLoader 제거하고 직접 파일 읽기**

```python
# 기존 코드from langchain_community.document_loaders import TextLoader

def add_document(self, file_path: str):
    loader = TextLoader(file_path, encoding='utf-8')
    documents = loader.load()

# 수정된 코드from langchain_core.documents import Document

def add_document(self, file_path: str):
# 직접 파일 읽기try:
        with open(file_path, 'r', encoding='utf-8') as f:
            content = f.read()
    except UnicodeDecodeError:
        with open(file_path, 'r', encoding='cp949') as f:
            content = f.read()

# Document 객체 생성
    documents = [Document(page_content=content, metadata={"source": file_path})]

```

---

## **🚨 문제 4: 로컬 임베딩 대용량 패키지 문제**

### **❌ 문제 상황**

```python
# 기존 코드from langchain_huggingface import HuggingFaceEmbeddings

self.embeddings = HuggingFaceEmbeddings(
    model_name="intfloat/multilingual-e5-large",# 2GB+ 용량
)

```

**문제점:**

- `sentence-transformers` 패키지 2GB+ 용량
- Docker 이미지 크기 급격히 증가
- 메모리 사용량 과다

### **✅ 해결 방법: OpenAI 임베딩 강제 사용**

```python
# 수정된 코드from langchain_openai import OpenAIEmbeddings

def __init__(self):
    use_remote = os.getenv("USE_REMOTE_EMBEDDINGS", "false").lower() == "true"

    if use_remote:
        self.embeddings = OpenAIEmbeddings(
            model="text-embedding-3-small",
            api_key=os.getenv("OPENAI_API_KEY")
        )
    else:
# 로컬 임베딩 비활성화print("[ERROR] 로컬 임베딩이 비활성화되었습니다.")
        raise ValueError("OpenAI 임베딩을 사용하세요.")

```

**환경변수 설정:**

```bash
# .env 파일
USE_REMOTE_EMBEDDINGS=true
OPENAI_API_KEY=your_openai_key

```

---

## **🚨 문제 5: LLM 제공자 폴백 처리**

### **❌ 문제 상황**

```python
# 기존 코드if llm_provider == "claude":
# Claude 설정elif llm_provider == "deepseek":
# DeepSeek 설정else:
# Ollama 설정 - 로컬 의존성 문제
    self.llm = OllamaLLM(model="llama3.2")

```

### **✅ 해결 방법: DeepSeek으로 폴백**

```python
# 수정된 코드if llm_provider == "claude":
    self.llm = ChatAnthropic(
        model=os.getenv("CLAUDE_MODEL", "claude-3-5-sonnet-20241022"),
        api_key=os.getenv("ANTHROPIC_API_KEY"),
    )
elif llm_provider == "deepseek":
    self.llm = ChatOpenAI(
        model=os.getenv("DEEPSEEK_MODEL", "deepseek-chat"),
        api_key=os.getenv("DEEPSEEK_API_KEY"),
        base_url="https://api.deepseek.com",
    )
elif llm_provider == "openai":
    self.llm = ChatOpenAI(
        model=os.getenv("OPENAI_MODEL", "gpt-4o-mini"),
        api_key=os.getenv("OPENAI_API_KEY"),
    )
else:
# 기본값을 DeepSeek으로 설정print("[WARNING] 지원되지 않는 LLM 제공자입니다. DeepSeek을 사용합니다.")
    self.llm = ChatOpenAI(
        model=os.getenv("DEEPSEEK_MODEL", "deepseek-chat"),
        api_key=os.getenv("DEEPSEEK_API_KEY"),
        base_url="https://api.deepseek.com",
    )

```

---

## **📋 최종 안정화된 의존성**

### **pyproject.toml**

```toml
dependencies = [
    "fastapi>=0.116.1",
    "langchain>=0.3.27",
    "langchain-anthropic>=0.3.18",# Claude 지원"langchain-openai>=0.3.28",# OpenAI/DeepSeek 지원"langchain-postgres>=0.0.15",# PostgreSQL 벡터스토어"psycopg2-binary>=2.9.10",# PostgreSQL 연결"psycopg[binary]>=3.2.9",# PostgreSQL v3 드라이버"pydantic>=2.11.7",
    "python-dotenv>=1.1.1",
    "uvicorn[standard]>=0.35.0",
]

```

이러한 단계별 수정을 통해 안정적인 RAG 서비스를 구축할 수 있었습니다.

# **RAG 서비스 트러블슈팅 - 코드 변경 예시**

## **🚨 문제 1: PostgreSQL 연결 오류 (psycopg2 vs psycopg)**

### **❌ 문제 상황**

```python
# 기존 코드 (main.py)import psycopg2# 오류 발생def _init_db(self):
    conn = psycopg2.connect(self.connection_string)# ModuleNotFoundError
```

**에러 메시지:**

```
ModuleNotFoundError: No module named 'psycopg2'
PostgreSQL connection failed

```

### **✅ 해결 방법**

```python
# 수정된 코드import psycopg# psycopg (v3) 사용def _init_db(self):
    conn = psycopg.connect(self.connection_string)# 정상 작동
```

**pyproject.toml 의존성 추가:**

```toml
# 기존dependencies = [
    "langchain-postgres>=0.0.15",
]

# 수정 후dependencies = [
    "langchain-postgres>=0.0.15",
    "psycopg2-binary>=2.9.10",# 추가"psycopg[binary]>=3.2.9",# 추가
]

```

---

## **🚨 문제 2: pgvector 스키마 접근 오류**

### **❌ 문제 상황**

```python
# 기존 연결 문자열
connection_string = f"{base_connection}?options=-csearch_path%3Ddungeontalk_rag"

```

**에러 메시지:**

```sql
ERROR: operator does not exist: vector <->
ERROR: schema "dungeontalk_rag" not found

```

### **✅ 해결 방법**

```python
# 수정된 연결 문자열 - public 스키마 포함
connection_string = f"{base_connection}?options=-csearch_path%3Ddungeontalk_rag%2Cpublic"

```

**변경 이유:**

- pgvector 연산자(`<->`)는 public 스키마에 설치됨
- dungeontalk_rag 스키마만 참조하면 pgvector 함수 접근 불가
- 두 스키마를 모두 포함해야 정상 작동

---

## **🚨 문제 3: LLM 의존성 누락 오류**

### **❌ 문제 상황**

```python
# main_ai_only.pyfrom langchain_anthropic import ChatAnthropic# ModuleNotFoundErrorfrom langchain_community.document_loaders import TextLoader# ImportError
```

**에러 메시지:**

```
ModuleNotFoundError: No module named 'langchain_anthropic'
ImportError: cannot import name 'TextLoader'

```

### **✅ 해결 방법 1: 의존성 복구**

```toml
# pyproject.toml에 추가dependencies = [
    "langchain-anthropic>=0.3.18",# Claude 지원 복구
]

```

### **✅ 해결 방법 2: TextLoader 제거하고 직접 파일 읽기**

```python
# 기존 코드from langchain_community.document_loaders import TextLoader

def add_document(self, file_path: str):
    loader = TextLoader(file_path, encoding='utf-8')
    documents = loader.load()

# 수정된 코드from langchain_core.documents import Document

def add_document(self, file_path: str):
# 직접 파일 읽기try:
        with open(file_path, 'r', encoding='utf-8') as f:
            content = f.read()
    except UnicodeDecodeError:
        with open(file_path, 'r', encoding='cp949') as f:
            content = f.read()

# Document 객체 생성
    documents = [Document(page_content=content, metadata={"source": file_path})]

```

---

## **🚨 문제 4: 로컬 임베딩 대용량 패키지 문제**

### **❌ 문제 상황**

```python
# 기존 코드from langchain_huggingface import HuggingFaceEmbeddings

self.embeddings = HuggingFaceEmbeddings(
    model_name="intfloat/multilingual-e5-large",# 2GB+ 용량
)

```

**문제점:**

- `sentence-transformers` 패키지 2GB+ 용량
- Docker 이미지 크기 급격히 증가
- 메모리 사용량 과다

### **✅ 해결 방법: OpenAI 임베딩 강제 사용**

```python
# 수정된 코드from langchain_openai import OpenAIEmbeddings

def __init__(self):
    use_remote = os.getenv("USE_REMOTE_EMBEDDINGS", "false").lower() == "true"

    if use_remote:
        self.embeddings = OpenAIEmbeddings(
            model="text-embedding-3-small",
            api_key=os.getenv("OPENAI_API_KEY")
        )
    else:
# 로컬 임베딩 비활성화print("[ERROR] 로컬 임베딩이 비활성화되었습니다.")
        raise ValueError("OpenAI 임베딩을 사용하세요.")

```

**환경변수 설정:**

```bash
# .env 파일
USE_REMOTE_EMBEDDINGS=true
OPENAI_API_KEY=your_openai_key

```

---

## **🚨 문제 5: LLM 제공자 폴백 처리**

### **❌ 문제 상황**

```python
# 기존 코드if llm_provider == "claude":
# Claude 설정elif llm_provider == "deepseek":
# DeepSeek 설정else:
# Ollama 설정 - 로컬 의존성 문제
    self.llm = OllamaLLM(model="llama3.2")

```

### **✅ 해결 방법: DeepSeek으로 폴백**

```python
# 수정된 코드if llm_provider == "claude":
    self.llm = ChatAnthropic(
        model=os.getenv("CLAUDE_MODEL", "claude-3-5-sonnet-20241022"),
        api_key=os.getenv("ANTHROPIC_API_KEY"),
    )
elif llm_provider == "deepseek":
    self.llm = ChatOpenAI(
        model=os.getenv("DEEPSEEK_MODEL", "deepseek-chat"),
        api_key=os.getenv("DEEPSEEK_API_KEY"),
        base_url="https://api.deepseek.com",
    )
elif llm_provider == "openai":
    self.llm = ChatOpenAI(
        model=os.getenv("OPENAI_MODEL", "gpt-4o-mini"),
        api_key=os.getenv("OPENAI_API_KEY"),
    )
else:
# 기본값을 DeepSeek으로 설정print("[WARNING] 지원되지 않는 LLM 제공자입니다. DeepSeek을 사용합니다.")
    self.llm = ChatOpenAI(
        model=os.getenv("DEEPSEEK_MODEL", "deepseek-chat"),
        api_key=os.getenv("DEEPSEEK_API_KEY"),
        base_url="https://api.deepseek.com",
    )

```

---

## **📋 최종 안정화된 의존성**

### **pyproject.toml**

```toml
dependencies = [
    "fastapi>=0.116.1",
    "langchain>=0.3.27",
    "langchain-anthropic>=0.3.18",# Claude 지원"langchain-openai>=0.3.28",# OpenAI/DeepSeek 지원"langchain-postgres>=0.0.15",# PostgreSQL 벡터스토어"psycopg2-binary>=2.9.10",# PostgreSQL 연결"psycopg[binary]>=3.2.9",# PostgreSQL v3 드라이버"pydantic>=2.11.7",
    "python-dotenv>=1.1.1",
    "uvicorn[standard]>=0.35.0",
]

```

이러한 단계별 수정을 통해 안정적인 RAG 서비스를 구축할 수 있었습니다.