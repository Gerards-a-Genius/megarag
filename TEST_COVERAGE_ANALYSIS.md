# Test Coverage Analysis for MegaRAG

## Executive Summary

**Current Test Coverage: 0%**

The MegaRAG codebase currently has **no automated tests**. This is a significant gap for a production application that handles:
- Document processing and storage
- AI-powered RAG (Retrieval-Augmented Generation)
- Authentication and API key management
- Multi-tenant organization support

This document outlines priority areas for test implementation and provides specific recommendations.

---

## Current State

### Source Code Inventory

| Category | File Count | Test Files | Coverage |
|----------|------------|------------|----------|
| API Routes | 32 | 0 | 0% |
| React Components | 13 | 0 | 0% |
| Library/Utils (lib/) | 29 | 0 | 0% |
| UI Components | 20 | 0 | 0% |
| Types | 2 | N/A | N/A |
| **Total** | **96** | **0** | **0%** |

### Testing Infrastructure

- **Testing Framework**: None installed
- **Coverage Tools**: None configured
- **CI/CD Integration**: None for tests
- **Manual Testing**: Only via `scripts/test-pipeline.ts` and `scripts/test-pipeline.sh`

---

## Priority Areas for Test Implementation

### Priority 1: Critical Business Logic (High Risk)

#### 1.1 Text Processing (`src/lib/processing/text-processor.ts`)

**Why it needs tests:**
- Core chunking logic that affects RAG quality
- Token estimation affects cost and performance
- Sentence/paragraph boundary detection is error-prone

**Recommended tests:**
```typescript
// text-processor.test.ts
describe('estimateTokenCount', () => {
  it('should estimate tokens for short text')
  it('should handle empty string')
  it('should handle special characters')
})

describe('chunkText', () => {
  it('should return single chunk for small text')
  it('should split large text into multiple chunks')
  it('should respect chunk size limits')
  it('should include overlap between chunks')
  it('should preserve sentence boundaries')
  it('should handle text without punctuation')
  it('should handle multiple paragraphs')
})
```

#### 1.2 API Key Cryptography (`src/lib/crypto/api-keys.ts`)

**Why it needs tests:**
- Security-critical functionality
- Hash/verify operations must be deterministic
- Key format validation prevents security issues

**Recommended tests:**
```typescript
// api-keys.test.ts
describe('generateApiKey', () => {
  it('should generate key with correct prefix')
  it('should generate unique keys')
  it('should produce consistent hash')
})

describe('isValidApiKeyFormat', () => {
  it('should accept valid api keys')
  it('should reject keys without prefix')
  it('should reject keys with invalid characters')
  it('should reject too-short keys')
})

describe('hashApiKey', () => {
  it('should produce consistent hashes')
  it('should produce different hashes for different keys')
})

describe('verifyPassword', () => {
  it('should verify correct passwords')
  it('should reject incorrect passwords')
  it('should handle malformed stored hashes')
})
```

#### 1.3 Rate Limiter (`src/lib/ratelimit/limiter.ts`)

**Why it needs tests:**
- Prevents abuse and ensures fair usage
- Time-based logic is notoriously hard to get right
- Critical for production stability

**Recommended tests:**
```typescript
// limiter.test.ts
describe('checkRateLimit', () => {
  it('should allow requests under limit')
  it('should block requests over limit')
  it('should reset after window expires')
  it('should track different actions separately')
  it('should track different identifiers separately')
})

describe('resetRateLimit', () => {
  it('should reset specific action')
  it('should reset all actions for identifier')
})
```

### Priority 2: RAG System (Core Functionality)

#### 2.1 Retriever (`src/lib/rag/retriever.ts`)

**Why it needs tests:**
- Core of the RAG functionality
- Multiple query modes (naive, local, global, hybrid, mix)
- Complex deduplication and merging logic

**Recommended tests:**
```typescript
// retriever.test.ts
describe('buildContext', () => {
  it('should format chunks correctly')
  it('should include entity context')
  it('should include relation context')
  it('should handle empty results')
})

describe('retrieveNaive', () => {
  it('should return chunks only')
  it('should not include entities or relations')
})

describe('retrieveHybrid', () => {
  it('should merge local and global results')
  it('should deduplicate chunks')
  it('should keep highest similarity scores')
})

describe('retrieve', () => {
  it('should route to correct mode')
  it('should default to mix mode')
  it('should generate embeddings for query')
})
```

#### 2.2 Response Generator (`src/lib/rag/response-generator.ts`)

**Why it needs tests:**
- Generates user-facing responses
- Handles custom system prompts
- Stream support for real-time responses

**Recommended tests:**
```typescript
// response-generator.test.ts
describe('buildUserPrompt', () => {
  it('should include entities when available')
  it('should include relations when available')
  it('should format source documents')
  it('should include the question')
})

describe('formatSources', () => {
  it('should truncate long content')
  it('should include document metadata')
  it('should deduplicate by document')
})

describe('generateResponse', () => {
  it('should return fallback when no context found')
  it('should use custom system prompt when provided')
  it('should use default model when not specified')
})
```

### Priority 3: Entity Extraction (Knowledge Graph)

#### 3.1 Entity Extractor (`src/lib/processing/entity-extractor.ts`)

**Why it needs tests:**
- Complex JSON parsing from AI responses
- Entity deduplication logic
- Relation mapping and validation

**Recommended tests:**
```typescript
// entity-extractor.test.ts
describe('extractEntitiesFromText', () => {
  it('should parse valid JSON response')
  it('should handle empty extractions')
  it('should handle malformed JSON')
  it('should validate entity structure')
})

describe('normalizeEntityName', () => {
  it('should lowercase names')
  it('should trim whitespace')
  it('should collapse multiple spaces')
})

describe('deduplicateEntities', () => {
  it('should merge duplicate entities')
  it('should collect all descriptions')
  it('should collect all source chunk IDs')
  it('should preserve original casing')
})

describe('mergeDescriptions', () => {
  it('should return single description unchanged')
  it('should combine unique descriptions')
  it('should remove duplicate descriptions')
})
```

### Priority 4: Authentication System

#### 4.1 API Authentication (`src/lib/auth/api-auth.ts`)

**Why it needs tests:**
- Guards all API endpoints
- Handles authorization scopes
- Error responses affect API consumers

**Recommended tests:**
```typescript
// api-auth.test.ts
describe('extractBearerToken', () => {
  it('should extract valid bearer token')
  it('should return null for missing header')
  it('should return null for malformed header')
  it('should be case-insensitive for Bearer')
})

describe('validateApiKey', () => {
  it('should reject missing authorization')
  it('should reject invalid format')
  it('should reject unknown keys')
  it('should reject expired keys')
  it('should return context for valid keys')
})

describe('hasScope', () => {
  it('should allow matching scope')
  it('should allow wildcard scope')
  it('should reject missing scope')
})

describe('withApiAuth', () => {
  it('should call handler for valid auth')
  it('should check required scopes')
  it('should check Gemini key requirement')
  it('should handle handler errors')
})
```

### Priority 5: Document Processing Pipeline

#### 5.1 Document Processor (`src/lib/processing/document-processor.ts`)

**Why it needs tests:**
- Handles multiple content types (text, tables, images)
- Complex content routing
- Error handling for failed processing

**Recommended tests:**
```typescript
// document-processor.test.ts
describe('processTextContent', () => {
  it('should chunk text content')
  it('should skip empty content')
  it('should assign correct chunk indices')
})

describe('processTableContent', () => {
  it('should generate table descriptions')
  it('should combine description with content')
  it('should handle description errors gracefully')
})

describe('processImageContent', () => {
  it('should generate image descriptions')
  it('should skip images without data')
  it('should create placeholder for failed images')
})

describe('isDocumentType', () => {
  it('should recognize PDF')
  it('should recognize DOCX')
  it('should recognize PPTX')
  it('should recognize XLSX')
  it('should reject unknown types')
})
```

---

## Recommended Testing Stack

### Framework: Vitest

**Why Vitest:**
- Native ESM support (matches Next.js 16)
- Fast execution with HMR
- Jest-compatible API (easy migration path)
- Built-in TypeScript support
- Works well with React Testing Library

### Installation

```bash
npm install -D vitest @testing-library/react @testing-library/jest-dom jsdom
```

### Configuration

```typescript
// vitest.config.ts
import { defineConfig } from 'vitest/config'
import react from '@vitejs/plugin-react'
import path from 'path'

export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',
    globals: true,
    setupFiles: ['./src/test/setup.ts'],
    coverage: {
      provider: 'v8',
      reporter: ['text', 'json', 'html'],
      exclude: [
        'node_modules/',
        'src/components/ui/', // Shadcn components
        '**/*.d.ts',
      ],
    },
  },
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
})
```

### Package.json Scripts

```json
{
  "scripts": {
    "test": "vitest",
    "test:ui": "vitest --ui",
    "test:coverage": "vitest --coverage",
    "test:ci": "vitest run --coverage"
  }
}
```

---

## Implementation Roadmap

### Phase 1: Foundation (Week 1)
1. Install Vitest and configure
2. Set up test utilities and mocks
3. Create tests for `text-processor.ts` (pure functions)
4. Create tests for `api-keys.ts` (crypto utilities)
5. Create tests for `limiter.ts` (rate limiting)

### Phase 2: Core RAG (Week 2)
1. Mock Supabase and Gemini clients
2. Create tests for `retriever.ts`
3. Create tests for `response-generator.ts`
4. Create tests for `entity-extractor.ts`

### Phase 3: Authentication (Week 3)
1. Create tests for `api-auth.ts`
2. Create tests for `admin-auth.ts`
3. Create integration tests for auth flow

### Phase 4: API Routes (Week 4)
1. Create tests for `/api/query` endpoint
2. Create tests for `/api/upload` endpoint
3. Create tests for `/api/chat` endpoints
4. Create tests for admin endpoints

### Phase 5: Components (Ongoing)
1. Create tests for `ChatInterface.tsx`
2. Create tests for `DocumentList.tsx`
3. Create tests for `DataExplorer.tsx`

---

## Coverage Goals

| Milestone | Target Coverage | Timeline |
|-----------|----------------|----------|
| Initial | 30% | End of Phase 1 |
| Core | 50% | End of Phase 2 |
| Stable | 70% | End of Phase 4 |
| Production | 80%+ | Ongoing |

---

## Mocking Strategy

### Supabase Client
```typescript
// src/test/mocks/supabase.ts
export const mockSupabaseAdmin = {
  from: vi.fn(() => ({
    select: vi.fn().mockReturnThis(),
    insert: vi.fn().mockReturnThis(),
    update: vi.fn().mockReturnThis(),
    delete: vi.fn().mockReturnThis(),
    eq: vi.fn().mockReturnThis(),
    in: vi.fn().mockReturnThis(),
  })),
  rpc: vi.fn(),
}
```

### Gemini Client
```typescript
// src/test/mocks/gemini.ts
export const mockGenerateContent = vi.fn()
export const mockGenerateEmbedding = vi.fn()
```

---

## Risk Assessment

### High Risk (No Tests)
- **Password hashing** - Security vulnerability if broken
- **API key validation** - Auth bypass if broken
- **Rate limiting** - DoS vulnerability if broken
- **Entity extraction JSON parsing** - Data loss if broken

### Medium Risk (No Tests)
- **Chunk deduplication** - Degraded RAG quality
- **Context building** - Poor response quality
- **Document type detection** - Processing failures

### Lower Risk (UI focused)
- **Component rendering** - Visual bugs
- **Theme switching** - UX issues
- **Loading states** - UX issues

---

## Quick Wins

These tests can be written immediately with minimal setup:

1. **`estimateTokenCount`** - Pure function, easy to test
2. **`isValidApiKeyFormat`** - Pure function, regex validation
3. **`normalizeEntityName`** - Pure function, string manipulation
4. **`isDocumentType`** - Pure function, array lookup
5. **`chunkText`** - Pure function, complex but testable
6. **`verifyPassword`** - Pure function, crypto operation

---

## Conclusion

The MegaRAG codebase has significant functionality with zero test coverage. The highest priority items are:

1. **Cryptography functions** - Security critical
2. **Text processing** - Core RAG quality
3. **Rate limiting** - Production stability
4. **API authentication** - Security boundary

Starting with pure utility functions allows building test infrastructure while minimizing mocking complexity. The recommended approach is to implement Vitest, start with the quick wins, then progressively add tests for more complex components.
