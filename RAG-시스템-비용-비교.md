<html>
<body>
<!--StartFragment--><h1>RAG 시스템 비용 비교 (2025년 기준)</h1>
<h2>1. Cloudflare AutoRAG </h2>
<h3>무료 티어</h3>
<ul>
<li><strong>월별 한도</strong>: 정확한 공개 정보 없음 (추정 1,000-10,000 호출)</li>
<li><strong>비용</strong>: $0</li>
<li><strong>제한</strong>: API 호출 횟수 기준 (토큰 개수 아님)</li>
<li>1회 호출 시마다 0.001 정도 추정</li>
<li></li>
</ul>

<h3>유료 티어 (추정)</h3>
<ul>
<li><strong>Pro</strong>: $20-50/월 (대략 10만 호출)</li>
<li><strong>비즈니스</strong>: $100-200/월 (대략 100만 호출)</li>
</ul>
<hr>
<h2>2. OpenAI Embeddings + 벡터 DB</h2>
<h3>OpenAI 임베딩 비용</h3>
<ul>
<li><strong>text-embedding-3-small</strong>: $0.02 / 1M 토큰 = <strong>$0.00002 / 1K 토큰</strong></li>
<li><strong>text-embedding-3-large</strong>: $0.13 / 1M 토큰 = <strong>$0.00013 / 1K 토큰</strong></li>
<li><strong>text-embedding-ada-002</strong>: $0.10 / 1M 토큰 = <strong>$0.0001 / 1K 토큰</strong></li>
</ul>
<h3>실제 사용량 계산 예시</h3>
<pre><code>TRPG 지식베이스 예상 크기:
- 문서 수: 1,000개
- 평균 문서 길이: 500 토큰
- 총 임베딩 비용 (초기): 500,000 토큰 × $0.00002 = $10

일일 쿼리 임베딩:
- 하루 100개 쿼리 × 20 토큰 = 2,000 토큰/일
- 월 비용: 60,000 토큰 × $0.00002 = $1.2/월

총 월 비용: $1.2 (거의 무료)
</code></pre>
<hr>
<hr>
<h2>4. 총 비용 비교 (월별)</h2>
<h3>소규모 프로젝트 (일 100 쿼리, 1K 문서)</h3>

솔루션 | 임베딩 | 벡터DB | 총 비용
-- | -- | -- | --
OpenAI + Chroma | $1.2 | $0 | $1.2
OpenAI + Qdrant | $1.2 | $0 | $1.2
OpenAI + Pinecone | $1.2 | $12.25 | $13.45
Cloudflare AutoRAG | $0 | ? | 토큰 제한


<hr>
<h3>현재 프로젝트 기준 예상</h3>
<pre><code>일일 사용량:
- 개발 테스트: 50회
- 실제 사용자: 20명 × 5회 = 100회
- 총 일일 쿼리: 150회
- 월별 쿼리: 4,500회

OpenAI + Chroma 비용:
- 쿼리 임베딩: 4,500 × 20토큰 × $0.00002 = $1.8/월
- 서버 비용: $0 (로컬 개발)
- 총 비용: $1.8/월

vs Cloudflare 무료 티어:
- 추정 월 한도: 3,000-5,000회
- 현재 사용량: 4,500회 → 한도 초과 가능성 높음

</code></pre>
<hr>
<h2>결론 및 권장사항</h2>
<h3><strong>즉시 권장</strong>: OpenAI + Chroma (로컬)</h3>
<ul>
<li><strong>비용</strong>: 월 $1-2 (거의 무료)</li>
<li><strong>안정성</strong>: 토큰 제한 없음</li>
<li><strong>구현</strong>: 1-2일 내 완료 가능</li>
</ul>
<!-- notionvc: 0c67ee3d-cec5-442e-ac4c-51f1b4c3af24 --><!--EndFragment-->
</body>
</html>