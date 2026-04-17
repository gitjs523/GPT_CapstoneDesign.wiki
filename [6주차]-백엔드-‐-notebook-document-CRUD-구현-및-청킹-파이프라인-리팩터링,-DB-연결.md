# [6주차] 백엔드 - Notebook/Document CRUD 및 문서 분석 파이프라인 구현

## 작업 개요

- Notebook / Document CRUD API를 구현하고 소유권 체크를 연결했다.
- 파이프라인 내 처리 전용 레코드와 JPA 엔티티를 분리해 청킹 파이프라인을 리팩토링했다.
- `SourceUnit` / `Section` / `Chunk`를 JPA 엔티티로 전환하고 비동기 분석 파이프라인을 DB에 연결했다.

## 주요 작업 내용

### 1. Notebook CRUD API 구현

- `GET /api/notebooks`, `POST /api/notebooks` 구현했다.
- `GET /api/notebooks/{notebookId}`, `PATCH /api/notebooks/{notebookId}`, `DELETE /api/notebooks/{notebookId}` 구현했다.
- 모든 엔드포인트에 소유권 체크(userId 일치 여부)가 적용된다.

### 2. Document CRUD API 구현

- `GET /api/notebooks/{notebookId}/documents`, `POST /api/notebooks/{notebookId}/documents` 구현했다.
- `GET /api/notebooks/{notebookId}/documents/{documentId}`, `DELETE /api/notebooks/{notebookId}/documents/{documentId}` 구현했다.
- `Document` JPA 엔티티 및 `AnalysisStatus` enum을 추가했다. (`UPLOADED` / `ANALYZING` / `COMPLETED` / `FAILED`)
- 업로드 시 파일 메타데이터(파일명, 파일 타입, 크기 등)를 DB에 저장하며, 분석 파이프라인은 비동기로 연결된다.

### 3. 청킹 파이프라인 리팩토링

- 파이프라인 내 메모리 전용 레코드와 JPA 엔티티의 이름 충돌을 해소했다.
  - 기존 `SourceUnit` / `Section` / `Chunk` 레코드를 `ExtractedSourceUnit` / `ExtractedSection` / `ExtractedChunk`로 rename
  - 원래 이름(`SourceUnit` / `Section` / `Chunk`)은 JPA 엔티티로 신규 생성
- `ChunkingService`, `ChunkComposer`, `SectionBuilder`, `DocumentIngestionService` 전체를 `Extracted*` 타입 기준으로 업데이트했다.

### 4. 문서 분석 파이프라인 DB 연결

- `SourceUnit`, `Section`, `Chunk` JPA 엔티티를 생성했다.
  - `Section`, `Chunk`의 `source_indices` 컬럼은 Hibernate 6 네이티브 배열 타입(`integer[]`)으로 매핑했다.
- Repository 추가: `SourceUnitRepository`, `SectionRepository`, `ChunkRepository`
- `Document` 엔티티에 분석 상태 전환 메서드를 추가했다: `startAnalysis()`, `completeAnalysis(pageCount)`, `failAnalysis(errorMessage)`
- `DocumentAnalysisService`를 신규 생성했다.
  - `@Async` + `@Transactional`로 문서 업로드 후 비동기 파이프라인을 실행하고 SourceUnit / Section / Chunk를 DB에 저장한다.
  - Chunk의 parent Section은 `sourceIndices` 포함 관계로 매칭한다.
- `DocumentService.createDocument()`가 `DocumentUploadCommand`를 받도록 변경하고 `analyzeAsync()` 트리거를 연결했다.

## 검증

- `GRADLE_USER_HOME=/tmp/gradle-home ./gradlew test` — 통과
- `docker compose -f docker-compose.yml config` — 통과

## 이슈 / 결정 사항

- 임베딩 모델(`qwen3-embedding:0.6b`) 출력 차원이 아직 미확정이다. 확정 후 V3 마이그레이션으로 `section.embedding vector(N)` 컬럼을 추가한다.
- Document 업로드 시 실제 파일 저장소(S3 등) 연결은 미구현 상태이며, 현재는 메타데이터만 저장한다.
- Ollama는 팀원 PC에서 실행 후 터널(ngrok 등)로 Spring에 접근하는 방식으로 유지한다. Free Tier EC2에서는 모델 실행이 불가하다.

## 다음 작업

- 임베딩 차원 확정 후 V3 마이그레이션 추가
- pgvector 연동 (임베딩 생성 + 저장 + 유사도 검색)
- `generation_job` 파이프라인 구현 (문제 생성 전체 흐름)
