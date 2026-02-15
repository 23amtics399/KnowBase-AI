# Design Document: KnowBase AI Chatbot Platform

## Overview

KnowBase AI is a Retrieval Augmented Generation (RAG) based chatbot platform that enables users to create personalized AI assistants trained on their own documents. The system architecture follows a three-tier design: a React frontend for user interaction, a Node.js backend for business logic and orchestration, and AWS services for storage, embeddings, and LLM capabilities.

The core workflow involves:
1. Document upload and chunking
2. Embedding generation and vector storage
3. Question processing and semantic retrieval
4. Context-aware answer generation using Amazon Bedrock
5. Response delivery with source attribution

The platform supports multi-tenancy with isolated knowledge bases per user, public sharing capabilities, and website embedding for broader accessibility.

## Architecture

### System Components

```mermaid
graph TB
    subgraph "Frontend Layer"
        UI[React Web Application]
        EmbedWidget[Embeddable Chat Widget]
    end
    
    subgraph "Backend Layer"
        API[Node.js REST API]
        AuthService[Authentication Service]
        DocProcessor[Document Processing Service]
        RAGEngine[RAG Query Engine]
        EmbedService[Embedding Service]
    end
    
    subgraph "AWS Services"
        S3[AWS S3 Storage]
        Bedrock[Amazon Bedrock LLM]
        VectorDB[Vector Database]
        RDS[(PostgreSQL RDS)]
    end
    
    UI --> API
    EmbedWidget --> API
    API --> AuthService
    API --> DocProcessor
    API --> RAGEngine
    DocProcessor --> EmbedService
    DocProcessor --> S3
    EmbedService --> Bedrock
    EmbedService --> VectorDB
    RAGEngine --> VectorDB
    RAGEngine --> Bedrock
    API --> RDS
```

### Technology Stack

**Frontend:**
- React 18+ with TypeScript
- React Router for navigation
- Axios for API communication
- TailwindCSS for styling
- React Query for state management

**Backend:**
- Node.js 18+ with Express.js
- TypeScript for type safety
- JWT for authentication
- Multer for file uploads
- Bull for job queues (async document processing)

**AWS Services:**
- Amazon Bedrock (Claude or Titan models for LLM)
- Amazon Bedrock Embeddings (Titan Embeddings)
- AWS S3 for document storage
- Amazon RDS PostgreSQL for metadata
- AWS Lambda (optional for serverless document processing)

**Vector Database:**
- Pinecone, Weaviate, or pgvector (PostgreSQL extension)
- Choice depends on scale requirements and cost considerations

## Components and Interfaces

### 1. Document Processing Service

**Responsibility:** Extract text from uploaded documents, chunk content, and coordinate embedding generation.

**Interface:**
```typescript
interface DocumentProcessingService {
  // Process uploaded document
  processDocument(
    file: Buffer,
    filename: string,
    mimeType: string,
    knowledgeBaseId: string,
    ownerId: string
  ): Promise<ProcessingResult>;
  
  // Delete document and cleanup
  deleteDocument(documentId: string): Promise<void>;
  
  // Get processing status
  getProcessingStatus(documentId: string): Promise<ProcessingStatus>;
}

interface ProcessingResult {
  documentId: string;
  status: 'processing' | 'completed' | 'failed';
  chunkCount?: number;
  error?: string;
}

interface ProcessingStatus {
  documentId: string;
  status: 'processing' | 'completed' | 'failed';
  progress: number; // 0-100
  chunksProcessed: number;
  totalChunks: number;
}
```

**Implementation Details:**
- Use `pdf-parse` for PDF extraction
- Use `mammoth` for DOCX extraction
- Plain text files read directly
- Chunking strategy: sliding window with 500-1000 token chunks, 100 token overlap
- Async processing using Bull queue to avoid blocking API requests
- Store original files in S3 with key pattern: `documents/{ownerId}/{knowledgeBaseId}/{documentId}`

### 2. Embedding Service

**Responsibility:** Generate vector embeddings for document chunks and queries using Amazon Bedrock.

**Interface:**
```typescript
interface EmbeddingService {
  // Generate embeddings for text chunks
  generateEmbeddings(texts: string[]): Promise<number[][]>;
  
  // Generate embedding for single query
  generateQueryEmbedding(query: string): Promise<number[]>;
  
  // Batch process with rate limiting
  batchGenerateEmbeddings(
    texts: string[],
    batchSize: number
  ): Promise<number[][]>;
}
```

**Implementation Details:**
- Use Amazon Bedrock Titan Embeddings model
- Embedding dimension: 1536 (Titan default)
- Batch size: 25 texts per API call (Bedrock limit)
- Implement exponential backoff for rate limiting
- Cache embeddings to avoid regeneration

### 3. Vector Database Service

**Responsibility:** Store and retrieve document chunk embeddings with metadata.

**Interface:**
```typescript
interface VectorDatabaseService {
  // Store chunk embeddings
  storeChunks(chunks: DocumentChunk[]): Promise<void>;
  
  // Semantic search for relevant chunks
  searchSimilar(
    queryEmbedding: number[],
    knowledgeBaseId: string,
    topK: number
  ): Promise<SearchResult[]>;
  
  // Delete chunks by document
  deleteChunksByDocument(documentId: string): Promise<void>;
  
  // Delete chunks by knowledge base
  deleteChunksByKnowledgeBase(knowledgeBaseId: string): Promise<void>;
}

interface DocumentChunk {
  id: string;
  documentId: string;
  knowledgeBaseId: string;
  content: string;
  embedding: number[];
  metadata: {
    filename: string;
    chunkIndex: number;
    pageNumber?: number;
  };
}

interface SearchResult {
  chunkId: string;
  content: string;
  score: number;
  metadata: {
    filename: string;
    documentId: string;
  };
}
```

**Implementation Details:**
- Use cosine similarity for vector search
- Index by knowledgeBaseId for efficient filtering
- Store metadata alongside vectors for source attribution
- Implement namespace isolation per knowledge base

### 4. RAG Query Engine

**Responsibility:** Orchestrate the retrieval and generation pipeline for answering questions.

**Interface:**
```typescript
interface RAGQueryEngine {
  // Answer question using RAG
  answerQuestion(
    question: string,
    knowledgeBaseId: string,
    chatHistory?: ChatMessage[]
  ): Promise<RAGResponse>;
  
  // Stream answer for real-time display
  streamAnswer(
    question: string,
    knowledgeBaseId: string,
    chatHistory?: ChatMessage[]
  ): AsyncGenerator<string>;
}

interface ChatMessage {
  role: 'user' | 'assistant';
  content: string;
}

interface RAGResponse {
  answer: string;
  sources: SourceReference[];
  confidence: number;
}

interface SourceReference {
  documentId: string;
  filename: string;
  chunkContent: string;
  relevanceScore: number;
}
```

**Implementation Details:**

**Retrieval Phase:**
1. Generate query embedding using EmbeddingService
2. Retrieve top 5-10 most similar chunks from VectorDatabaseService
3. Re-rank results by relevance score (threshold: 0.7)
4. If no chunks above threshold, return "no information available" response

**Generation Phase:**
1. Construct prompt with system instructions, retrieved context, and question
2. Include chat history for conversational context (last 5 messages)
3. Call Amazon Bedrock with Claude or Titan model
4. Parse response and extract source references
5. Return structured response with answer and sources

**Prompt Template:**
```
You are a helpful AI assistant that answers questions based strictly on the provided context.

Context from knowledge base:
{retrieved_chunks}

Chat History:
{chat_history}

User Question: {question}

Instructions:
- Answer the question using ONLY the information in the provided context
- If the context doesn't contain relevant information, say "I don't have information about that in the knowledge base"
- Cite which document(s) you used to answer
- Be concise and accurate
- Do not use external knowledge or make assumptions

Answer:
```

### 5. Knowledge Base Service

**Responsibility:** Manage knowledge base CRUD operations and ownership.

**Interface:**
```typescript
interface KnowledgeBaseService {
  // Create new knowledge base
  createKnowledgeBase(
    name: string,
    description: string,
    ownerId: string
  ): Promise<KnowledgeBase>;
  
  // Get knowledge bases for owner
  getKnowledgeBases(ownerId: string): Promise<KnowledgeBase[]>;
  
  // Get single knowledge base
  getKnowledgeBase(id: string): Promise<KnowledgeBase>;
  
  // Update knowledge base
  updateKnowledgeBase(
    id: string,
    updates: Partial<KnowledgeBase>
  ): Promise<KnowledgeBase>;
  
  // Delete knowledge base
  deleteKnowledgeBase(id: string): Promise<void>;
  
  // Add document to knowledge base
  addDocument(
    knowledgeBaseId: string,
    documentId: string
  ): Promise<void>;
  
  // List documents in knowledge base
  listDocuments(knowledgeBaseId: string): Promise<Document[]>;
}

interface KnowledgeBase {
  id: string;
  name: string;
  description: string;
  ownerId: string;
  createdAt: Date;
  updatedAt: Date;
  documentCount: number;
}

interface Document {
  id: string;
  filename: string;
  mimeType: string;
  size: number;
  uploadedAt: Date;
  status: 'processing' | 'completed' | 'failed';
}
```

### 6. SharedChatbot Service

**Responsibility:** Manage public chatbot sharing and embedding.

**Interface:**
```typescript
interface SharedChatbotService {
  // Create shareable chatbot
  createSharedChatbot(
    knowledgeBaseId: string,
    config: SharedChatbotConfig
  ): Promise<SharedChatbot>;
  
  // Get shared chatbot by public ID
  getSharedChatbot(publicId: string): Promise<SharedChatbot>;
  
  // Update shared chatbot config
  updateSharedChatbot(
    id: string,
    config: Partial<SharedChatbotConfig>
  ): Promise<SharedChatbot>;
  
  // Disable/enable shared chatbot
  toggleSharedChatbot(id: string, enabled: boolean): Promise<void>;
  
  // Generate embed code
  generateEmbedCode(publicId: string): Promise<EmbedCode>;
  
  // Delete shared chatbot
  deleteSharedChatbot(id: string): Promise<void>;
}

interface SharedChatbotConfig {
  title: string;
  welcomeMessage: string;
  primaryColor?: string;
  position?: 'bottom-right' | 'bottom-left';
  allowAnonymous: boolean;
}

interface SharedChatbot {
  id: string;
  publicId: string; // UUID for public URL
  knowledgeBaseId: string;
  ownerId: string;
  config: SharedChatbotConfig;
  enabled: boolean;
  createdAt: Date;
  publicUrl: string; // Computed: /chat/{publicId}
}

interface EmbedCode {
  htmlSnippet: string;
  scriptUrl: string;
  iframeCode: string;
}
```

**Implementation Details:**
- Generate cryptographically secure random publicId (UUID v4)
- Public URL pattern: `https://knowbase.ai/chat/{publicId}`
- Embed code includes iframe with postMessage communication
- Widget script hosted on CDN for fast loading
- CORS configuration allows embedding on any domain

### 7. Chat Session Service

**Responsibility:** Manage chat history and session state.

**Interface:**
```typescript
interface ChatSessionService {
  // Create new chat session
  createSession(
    knowledgeBaseId: string,
    userId?: string
  ): Promise<ChatSession>;
  
  // Get session by ID
  getSession(sessionId: string): Promise<ChatSession>;
  
  // Add message to session
  addMessage(
    sessionId: string,
    message: ChatMessage
  ): Promise<void>;
  
  // Get session history
  getHistory(sessionId: string): Promise<ChatMessage[]>;
  
  // List sessions for user
  listSessions(
    userId: string,
    knowledgeBaseId?: string
  ): Promise<ChatSession[]>;
  
  // Delete session
  deleteSession(sessionId: string): Promise<void>;
}

interface ChatSession {
  id: string;
  knowledgeBaseId: string;
  userId?: string; // null for anonymous visitors
  createdAt: Date;
  lastMessageAt: Date;
  messageCount: number;
}
```

**Implementation Details:**
- Store sessions in PostgreSQL with TTL (30 days for anonymous, permanent for authenticated)
- Index by userId and knowledgeBaseId for efficient queries
- Implement pagination for message history
- Store messages with timestamps and role (user/assistant)

### 8. Authentication Service

**Responsibility:** Handle user authentication and authorization.

**Interface:**
```typescript
interface AuthenticationService {
  // Register new user
  register(
    email: string,
    password: string,
    name: string
  ): Promise<AuthResult>;
  
  // Login user
  login(email: string, password: string): Promise<AuthResult>;
  
  // Verify JWT token
  verifyToken(token: string): Promise<TokenPayload>;
  
  // Refresh access token
  refreshToken(refreshToken: string): Promise<AuthResult>;
  
  // Logout user
  logout(userId: string): Promise<void>;
}

interface AuthResult {
  accessToken: string;
  refreshToken: string;
  user: User;
}

interface TokenPayload {
  userId: string;
  email: string;
  iat: number;
  exp: number;
}

interface User {
  id: string;
  email: string;
  name: string;
  createdAt: Date;
}
```

**Implementation Details:**
- Use bcrypt for password hashing (10 rounds)
- JWT access tokens expire in 1 hour
- JWT refresh tokens expire in 7 days
- Store refresh tokens in database for revocation capability
- Implement rate limiting on login endpoint (5 attempts per 15 minutes)

## Data Models

### PostgreSQL Schema

```sql
-- Users table
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  name VARCHAR(255) NOT NULL,
  storage_quota_bytes BIGINT DEFAULT 1073741824, -- 1GB default
  storage_used_bytes BIGINT DEFAULT 0,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Knowledge bases table
CREATE TABLE knowledge_bases (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  owner_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  name VARCHAR(255) NOT NULL,
  description TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  UNIQUE(owner_id, name)
);

-- Documents table
CREATE TABLE documents (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  knowledge_base_id UUID NOT NULL REFERENCES knowledge_bases(id) ON DELETE CASCADE,
  filename VARCHAR(255) NOT NULL,
  mime_type VARCHAR(100) NOT NULL,
  size_bytes BIGINT NOT NULL,
  s3_key VARCHAR(500) NOT NULL,
  status VARCHAR(50) DEFAULT 'processing',
  error_message TEXT,
  chunk_count INTEGER DEFAULT 0,
  uploaded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  processed_at TIMESTAMP
);

-- Shared chatbots table
CREATE TABLE shared_chatbots (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  public_id UUID UNIQUE NOT NULL DEFAULT gen_random_uuid(),
  knowledge_base_id UUID NOT NULL REFERENCES knowledge_bases(id) ON DELETE CASCADE,
  owner_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  title VARCHAR(255) NOT NULL,
  welcome_message TEXT,
  primary_color VARCHAR(7),
  position VARCHAR(20) DEFAULT 'bottom-right',
  enabled BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Chat sessions table
CREATE TABLE chat_sessions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  knowledge_base_id UUID NOT NULL REFERENCES knowledge_bases(id) ON DELETE CASCADE,
  user_id UUID REFERENCES users(id) ON DELETE SET NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  last_message_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  expires_at TIMESTAMP
);

-- Chat messages table
CREATE TABLE chat_messages (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  session_id UUID NOT NULL REFERENCES chat_sessions(id) ON DELETE CASCADE,
  role VARCHAR(20) NOT NULL CHECK (role IN ('user', 'assistant')),
  content TEXT NOT NULL,
  sources JSONB, -- Array of source references
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Refresh tokens table
CREATE TABLE refresh_tokens (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  token_hash VARCHAR(255) NOT NULL,
  expires_at TIMESTAMP NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_knowledge_bases_owner ON knowledge_bases(owner_id);
CREATE INDEX idx_documents_kb ON documents(knowledge_base_id);
CREATE INDEX idx_shared_chatbots_public ON shared_chatbots(public_id);
CREATE INDEX idx_chat_sessions_kb ON chat_sessions(knowledge_base_id);
CREATE INDEX idx_chat_sessions_user ON chat_sessions(user_id);
CREATE INDEX idx_chat_messages_session ON chat_messages(session_id);
CREATE INDEX idx_refresh_tokens_user ON refresh_tokens(user_id);
```

### Vector Database Schema (Pinecone Example)

```typescript
// Pinecone index configuration
{
  name: "knowbase-embeddings",
  dimension: 1536, // Titan Embeddings dimension
  metric: "cosine",
  metadata_config: {
    indexed: [
      "knowledge_base_id",
      "document_id",
      "filename"
    ]
  }
}

// Vector record structure
{
  id: "chunk_{uuid}",
  values: [0.123, -0.456, ...], // 1536-dimensional embedding
  metadata: {
    knowledge_base_id: "kb_uuid",
    document_id: "doc_uuid",
    filename: "example.pdf",
    content: "The actual text chunk content...",
    chunk_index: 0,
    page_number: 1
  }
}
```

## Error Handling

### Error Categories

1. **Client Errors (4xx)**
   - 400 Bad Request: Invalid input, malformed requests
   - 401 Unauthorized: Missing or invalid authentication
   - 403 Forbidden: Insufficient permissions
   - 404 Not Found: Resource doesn't exist
   - 413 Payload Too Large: File size exceeds limit
   - 429 Too Many Requests: Rate limit exceeded

2. **Server Errors (5xx)**
   - 500 Internal Server Error: Unexpected server errors
   - 502 Bad Gateway: External service (Bedrock, S3) failure
   - 503 Service Unavailable: Temporary service outage
   - 504 Gateway Timeout: External service timeout

### Error Response Format

```typescript
interface ErrorResponse {
  error: {
    code: string;
    message: string;
    details?: any;
    timestamp: string;
  };
}

// Example error codes
const ErrorCodes = {
  // Authentication
  INVALID_CREDENTIALS: 'auth/invalid-credentials',
  TOKEN_EXPIRED: 'auth/token-expired',
  
  // Document processing
  UNSUPPORTED_FILE_TYPE: 'document/unsupported-type',
  FILE_TOO_LARGE: 'document/file-too-large',
  PROCESSING_FAILED: 'document/processing-failed',
  
  // Knowledge base
  KB_NOT_FOUND: 'kb/not-found',
  KB_ACCESS_DENIED: 'kb/access-denied',
  STORAGE_QUOTA_EXCEEDED: 'kb/quota-exceeded',
  
  // RAG
  NO_RELEVANT_CONTEXT: 'rag/no-context',
  LLM_SERVICE_ERROR: 'rag/llm-error',
  EMBEDDING_GENERATION_FAILED: 'rag/embedding-failed',
  
  // Shared chatbot
  CHATBOT_DISABLED: 'shared/chatbot-disabled',
  CHATBOT_NOT_FOUND: 'shared/not-found'
};
```

### Error Handling Strategy

**Document Processing Errors:**
- Catch file parsing errors and return specific error messages
- Implement retry logic for transient S3 upload failures (3 retries with exponential backoff)
- Store error details in database for debugging
- Notify user via UI when processing fails

**LLM Service Errors:**
- Implement circuit breaker pattern for Bedrock API calls
- Fallback to cached responses when available
- Display user-friendly error messages ("Service temporarily unavailable")
- Log detailed error information for monitoring

**Vector Database Errors:**
- Retry failed vector insertions (3 attempts)
- Implement graceful degradation if search fails
- Cache recent query results to reduce load

**Rate Limiting:**
- Implement token bucket algorithm
- Per-user limits: 100 questions per hour
- Per-IP limits for anonymous users: 20 questions per hour
- Return 429 with Retry-After header

## Testing Strategy

### Unit Testing

**Focus Areas:**
- Document text extraction functions
- Chunking algorithm correctness
- Prompt template construction
- Error response formatting
- Authentication token generation and validation
- Database query functions

**Tools:**
- Jest for Node.js backend testing
- React Testing Library for frontend components
- Supertest for API endpoint testing

**Example Unit Tests:**
- Test PDF text extraction with sample files
- Test chunking with various text sizes
- Test JWT token expiration handling
- Test error response formatting
- Test access control logic

### Property-Based Testing

Property-based testing will validate universal correctness properties across randomized inputs. Each property test will run a minimum of 100 iterations using a property-based testing library.

**Library Selection:**
- **fast-check** for TypeScript/JavaScript (recommended for Node.js backend)

**Configuration:**
- Minimum 100 iterations per property test
- Each test tagged with: **Feature: knowbase-ai-chatbot-platform, Property {N}: {property_text}**


## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Property 1: File Type Acceptance

*For any* valid document file (PDF, TXT, or DOCX), the system should accept and begin processing the file without rejection.

**Validates: Requirements 1.1**

### Property 2: Text Extraction Completeness

*For any* uploaded document with text content, the extraction process should produce non-empty text output.

**Validates: Requirements 1.2**

### Property 3: Chunking Coverage and Size Bounds

*For any* extracted text, the generated chunks should: (1) collectively contain all the original text content, (2) each be within the configured size bounds (500-1000 tokens), and (3) have appropriate overlap between consecutive chunks.

**Validates: Requirements 1.3**

### Property 4: Embedding Dimension Consistency

*For any* text input (document chunk or query), the generated embedding should have the correct dimension (1536 for Titan Embeddings) and contain valid numeric values.

**Validates: Requirements 1.4, 3.1**

### Property 5: Vector Storage Round-trip

*For any* document chunk with embedding, storing it in the vector database and then retrieving it by ID should return the same content and metadata.

**Validates: Requirements 1.5, 8.1**

### Property 6: Error Message Descriptiveness

*For any* operation that fails (document upload, processing, or query), the system should return an error response containing a specific error code and human-readable message.

**Validates: Requirements 1.6, 9.1**

### Property 7: Processing Status Accuracy

*For any* document that completes processing successfully, querying its status should return "completed" with the correct chunk count.

**Validates: Requirements 1.7**

### Property 8: Knowledge Base Creation

*For any* valid knowledge base name and owner ID, creating a knowledge base should succeed and return a unique identifier.

**Validates: Requirements 2.1**

### Property 9: Unique Identifier Generation

*For any* set of created entities (knowledge bases, documents, shared chatbots), all generated IDs should be unique with no collisions.

**Validates: Requirements 2.2, 8.2**

### Property 10: Document Addition Increases Count

*For any* knowledge base, adding a document should increase the document count by exactly one.

**Validates: Requirements 2.3**

### Property 11: Document Listing Completeness

*For any* knowledge base with N documents added, listing documents should return exactly N documents with correct metadata.

**Validates: Requirements 2.4**

### Property 12: Document Deletion Removes from List

*For any* document in a knowledge base, deleting it should result in it no longer appearing in the document list.

**Validates: Requirements 2.5**

### Property 13: Knowledge Base Deletion Removes Entity

*For any* knowledge base, deleting it should make it no longer retrievable by its ID.

**Validates: Requirements 2.6**

### Property 14: Cascade Deletion Completeness

*For any* knowledge base or document, deleting it should remove all associated data (embeddings from vector DB, files from S3, database records).

**Validates: Requirements 2.7, 8.4**

### Property 15: Semantic Search Relevance Ordering

*For any* query embedding and knowledge base, the retrieved chunks should be ordered by descending relevance score (cosine similarity).

**Validates: Requirements 3.2**

### Property 16: Answer Source Attribution

*For any* generated answer, the response should include source references containing document IDs and filenames.

**Validates: Requirements 3.7**

### Property 17: SharedChatbot Creation Success

*For any* knowledge base owned by a user, creating a shared chatbot should succeed and return a unique public ID.

**Validates: Requirements 4.1**

### Property 18: Public URL Uniqueness

*For any* set of created shared chatbots, all generated public URLs should be unique.

**Validates: Requirements 4.2**

### Property 19: Visitor Question Functionality

*For any* enabled shared chatbot, visitors should be able to submit questions and receive answers.

**Validates: Requirements 4.4**

### Property 20: Visitor Access Control

*For any* visitor (non-owner) accessing a shared chatbot, attempts to upload, modify, or delete documents should be rejected with a 403 Forbidden error.

**Validates: Requirements 4.5, 7.4, 8.7**

### Property 21: SharedChatbot State Management

*For any* shared chatbot, disabling it should change its enabled status to false, and subsequent access attempts should be rejected.

**Validates: Requirements 4.6, 4.7**

### Property 22: Embed Code Generation

*For any* shared chatbot, generating embed code should produce output containing both HTML snippet and JavaScript URL.

**Validates: Requirements 5.1, 5.2**

### Property 23: Embed Code Configuration Reflection

*For any* shared chatbot configuration change (title, color, position), the generated embed code should reflect the updated configuration.

**Validates: Requirements 5.5**

### Property 24: Chat Session Creation on First Interaction

*For any* first message sent to a chatbot, a new chat session should be created with a unique session ID.

**Validates: Requirements 6.1, 7.3**

### Property 25: Message Persistence Round-trip

*For any* question-answer exchange in a session, storing it and then retrieving the session history should include that exchange with correct content and ordering.

**Validates: Requirements 6.2**

### Property 26: Session History Completeness

*For any* chat session with N messages, retrieving the history should return exactly N messages in chronological order.

**Validates: Requirements 6.3**

### Property 27: Owner Chat History Access

*For any* shared chatbot, the owner should be able to retrieve all chat sessions associated with that chatbot.

**Validates: Requirements 6.6**

### Property 28: Chat History Deletion

*For any* owner's chat session, clearing it should remove all messages, resulting in an empty history.

**Validates: Requirements 6.7**

### Property 29: Authentication Required for Protected Endpoints

*For any* knowledge base management endpoint, requests without valid authentication tokens should be rejected with 401 Unauthorized.

**Validates: Requirements 7.1**

### Property 30: Account Registration Success

*For any* valid email and password combination not already in use, account creation should succeed and return a user ID.

**Validates: Requirements 7.2**

### Property 31: Owner Authorization Enforcement

*For any* owner attempting to access another owner's knowledge base, the request should be rejected with 403 Forbidden.

**Validates: Requirements 7.4, 8.7**

### Property 32: Public SharedChatbot Access

*For any* enabled shared chatbot, unauthenticated requests to the public URL should be allowed and return the chat interface.

**Validates: Requirements 7.5**

### Property 33: Logout Token Invalidation

*For any* authenticated session, after logout, the access token should be invalid and rejected for subsequent requests.

**Validates: Requirements 7.6**

### Property 34: Expired Token Rejection

*For any* expired authentication token, requests to protected endpoints should be rejected with 401 Unauthorized and token_expired error code.

**Validates: Requirements 7.7**

### Property 35: Document Metadata Completeness

*For any* stored document, its metadata should include all required fields: filename, upload date, owner ID, size, and mime type.

**Validates: Requirements 8.3**

### Property 36: Storage Quota Enforcement

*For any* owner account, when storage used reaches the quota limit, new document uploads should be rejected with a quota_exceeded error.

**Validates: Requirements 8.5**

### Property 37: Malformed Document Graceful Handling

*For any* corrupted or malformed document upload, the system should return an error response without crashing or entering an invalid state.

**Validates: Requirements 9.6**

### Property 38: Asynchronous Upload Processing

*For any* document upload request, the API should return a success response with processing status before the document processing completes.

**Validates: Requirements 10.4**

### Property 39: Processing Status Queryability

*For any* document being processed, querying its status should return current progress information including chunks processed and total chunks.

**Validates: Requirements 10.5**

## Integration Testing

Beyond property-based tests, integration tests will verify end-to-end workflows:

**Test Scenarios:**
1. Complete document upload flow: upload → process → chunk → embed → store → query
2. RAG query flow: question → embed → retrieve → generate → respond
3. SharedChatbot creation and visitor interaction flow
4. Authentication flow: register → login → access protected resource → logout
5. Embed code generation and CORS handling
6. Session persistence across multiple interactions

**Tools:**
- Supertest for API integration tests
- Testcontainers for PostgreSQL and vector DB in tests
- AWS SDK mocks for S3 and Bedrock
- Playwright for end-to-end browser testing of embedded widgets
