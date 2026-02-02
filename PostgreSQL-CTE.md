<h3>🧑‍🔬 재귀 CTE 학습정리</h3>
<p>→ <a href="https://www.notion.so/CTE-2e9d67b99e80802ebc8afbb37b150e16?pvs=21">재귀 CTE란?</a></p>
<h1>1️⃣ 재귀 CTE를 사용하는 이유</h1>
<p>프로젝트에서 <strong>Record는 그래프의 노드</strong>, <strong>Connection은 노드 간의 방향성 있는 엣지(from → to)</strong> 를 의미한다.</p>
<p>요구사항은 다음과 같았다.</p>
<ul>
<li>특정 기록(startRecordId)을 기준으로 <strong>연결된 모든 기록(노드)</strong> 을 찾는다.</li>
<li>그 노드들 사이의 <strong>연결 관계(엣지)</strong> 를 <strong>한 번의 SQL 실행으로</strong> 가져온다.</li>
</ul>
<p>즉,</p>
<blockquote>
<p>그래프를 형성하는 연결 컴포넌트를 전부 탐색한다.</p>
</blockquote>
<h2>📌 프로젝트에서 사용한 재귀 CTE</h2>
<h3><strong>그래프 연결 컴포넌트 탐색 쿼리</strong></h3>
<pre><code class="language-sql">WITH RECURSIVE reach AS (
  SELECT ${startRecordId}::bigint AS node_id, ARRAY[${startRecordId}::bigint] AS visited
  UNION ALL
  SELECT c.to_record_id AS node_id, r.visited || c.to_record_id
  FROM reach r
  JOIN connections c
    ON c.from_record_id = r.node_id
   AND c.user_id = ${userId}
  WHERE NOT (c.to_record_id = ANY(r.visited))
),
component_nodes AS MATERIALIZED (
  SELECT DISTINCT node_id
  FROM reach
),
component_edges AS MATERIALIZED (
  SELECT DISTINCT
    LEAST(c.from_record_id, c.to_record_id)    AS a_id,
    GREATEST(c.from_record_id, c.to_record_id) AS b_id
  FROM connections c
  JOIN component_nodes n1 ON n1.node_id = c.from_record_id
  JOIN component_nodes n2 ON n2.node_id = c.to_record_id
  WHERE c.user_id = ${userId}
)
SELECT
  'node'::text AS row_type,
  r.public_id   AS node_public_id,
  ST_Y(r.location) AS latitude,
  ST_X(r.location) AS longitude,
  NULL::text AS from_public_id,
  NULL::text AS to_public_id
FROM records r
JOIN component_nodes cn ON cn.node_id = r.id
WHERE r.user_id = ${userId}

UNION ALL

SELECT
  'edge'::text AS row_type,
  NULL::text AS node_public_id,
  NULL::double precision AS latitude,
  NULL::double precision AS longitude,
  ra.public_id AS from_public_id,
  rb.public_id AS to_public_id
FROM component_edges e
JOIN records ra ON ra.id = e.a_id
JOIN records rb ON rb.id = e.b_id

ORDER BY row_type, node_public_id, from_public_id, to_public_id;
</code></pre>
<h1>2️⃣ 전체 구조 요약</h1>
<p>이 쿼리는 <strong>4단계 파이프라인</strong>으로 구성된다.</p>
<pre><code>startRecordId
   ↓
[reach]            ← 재귀 CTE (그래프 탐색)
   ↓
[component_nodes]  ← 연결 컴포넌트의 노드 집합
   ↓
[component_edges]  ← 노드 집합 내부의 엣지 집합
   ↓
node / edge 결과를 UNION ALL로 반환
</code></pre>
<h1>3️⃣ 쿼리 동작 과정</h1>
<h2>1단계: reach — 그래프 탐색용 재귀 CTE</h2>
<pre><code class="language-sql">WITH RECURSIVE reach AS (
  -- Anchor
  SELECT
    ${startRecordId}::bigint AS node_id,
    ARRAY[${startRecordId}::bigint] AS visited

  UNION ALL

  -- Recursive
  SELECT
    c.to_record_id AS node_id,
    r.visited || c.to_record_id
  FROM reach r
  JOIN connections c
    ON c.from_record_id = r.node_id
   AND c.user_id = ${userId}
  WHERE NOT (c.to_record_id = ANY(r.visited))
)
</code></pre>
<h3><strong>🔹 역할</strong></h3>
<ul>
<li>startRecordId에서 출발해</li>
<li>connections(from → to)를 따라가며</li>
<li><strong>도달 가능한 모든 노드</strong>를 찾는다</li>
</ul>
<p>즉, <strong>그래프 탐색(BFS와 동일한 개념)</strong> 이다.</p>
<h3><strong>🔹 Anchor member (기저 쿼리)</strong></h3>
<pre><code class="language-sql">SELECT
  startRecordId AS node_id,
  [startRecordId] AS visited
</code></pre>
<ul>
<li>탐색 시작점</li>
<li>visited 배열은 <strong>이미 방문한 노드 기록용</strong></li>
<li>사이클 그래프에서 <strong>무한 재귀 방지</strong>를 위한 핵심 장치</li>
</ul>
<blockquote>
<p>❗ 이 visited 배열이 없으면 A → B → C → A 같은 구조에서 쿼리는 절대 끝나지 않는다.</p>
</blockquote>
<h3><strong>🔹 Recursive member (재귀 확장)</strong></h3>
<pre><code class="language-sql">SELECT
  c.to_record_id,
  r.visited || c.to_record_id
FROM reach r
JOIN connections c ON c.from_record_id = r.node_id
WHERE NOT (c.to_record_id = ANY(r.visited))
</code></pre>
<ul>
<li>현재 노드에서 <strong>다음 노드로 이동</strong></li>
<li>방문하지 않은 노드만 확장</li>
<li>결과는 매 반복마다 reach에 누적된다</li>
</ul>
<h3><strong>🔹 실행 모델 요약</strong></h3>

반복 | 새로 추가되는 node
-- | --
Anchor | startRecord
1회차 | start와 직접 연결된 노드
2회차 | 1회차의  노드들과 연결된 노드
… | 더 이상 확장 불가 시 종료


<p>➡ <strong>결과적으로 reach에는 연결 컴포넌트 전체 노드가 들어간다.</strong></p>
<h2>2단계: component_nodes — 노드 집합 추출</h2>
<pre><code class="language-sql">component_nodes AS MATERIALIZED (
  SELECT DISTINCT node_id
  FROM reach
)
</code></pre>
<h3><strong>🔹 역할</strong></h3>
<ul>
<li>reach의 결과는 <strong>경로 기반 결과</strong>라 중복이 있을 수 있음</li>
<li>여기서는 <strong>“연결 컴포넌트에 속한 노드 집합”</strong> 만 필요</li>
</ul>
<h3><strong>🔹 MATERIALIZED를 사용한 이유</strong></h3>
<ul>
<li>이후 CTE에서 <strong>여러 번 참조</strong></li>
<li>재귀 결과를 <strong>고정된 중간 결과로 캐싱</strong></li>
<li>실행 계획 예측 가능성 ↑</li>
</ul>
<h2>3단계: component_edges — 내부 엣지 추출</h2>
<pre><code class="language-sql">component_edges AS MATERIALIZED (
  SELECT DISTINCT
    LEAST(c.from_record_id, c.to_record_id)    AS a_id,
    GREATEST(c.from_record_id, c.to_record_id) AS b_id
  FROM connections c
  JOIN component_nodes n1 ON n1.node_id = c.from_record_id
  JOIN component_nodes n2 ON n2.node_id = c.to_record_id
  WHERE c.user_id = ${userId}
)
</code></pre>
<h3><strong>🔹 역할</strong></h3>
<ul>
<li><strong>노드 집합 내부에 존재하는 모든 연결 관계</strong>를 수집</li>
<li>그래프의 <strong>엣지 목록</strong> 생성</li>
</ul>
<h3><strong>🔹 LEAST / GREATEST를 쓰는 이유</strong></h3>
<ul>
<li>(A → B) 와 (B → A) 를 <strong>같은 엣지로 취급</strong></li>
<li>방향성과 무관한 <strong>무방향 그래프 표현</strong>을 만들기 위함</li>
<li>중복 엣지 제거를 SQL 레벨에서 해결</li>
</ul>
<h2>4단계: 노드 / 엣지 결과를 하나의 결과셋으로 반환</h2>
<h3><strong>🔹 노드 행</strong></h3>
<pre><code class="language-sql">SELECT
  'node' AS row_type,
  r.public_id,
  latitude,
  longitude,
  NULL, NULL
FROM records r
JOIN component_nodes cn ON cn.node_id = r.id
</code></pre>
<h3><strong>🔹 엣지 행</strong></h3>
<pre><code class="language-sql">SELECT
  'edge' AS row_type,
  NULL,
  NULL,
  NULL,
  from_public_id,
  to_public_id
FROM component_edges
</code></pre>
<h3><strong>🔹 UNION ALL 하는 이유</strong></h3>
<ul>
<li>API에서는 <strong>nodes + edges를 한 번에 내려주기</strong></li>
<li>DB 왕복 1회</li>
<li>서버에서는 row_type 기준으로 분리 처리</li>
</ul>
<h1>✅ 결론</h1>
<p>재귀 CTE를 사용해 한번의 쿼리 실행으로, 특정 기록을 시작점으로 그래프 전체 연결 컴포넌트를 탐색하고 노드와 엣지를 동시에 반환한다.</p># 
