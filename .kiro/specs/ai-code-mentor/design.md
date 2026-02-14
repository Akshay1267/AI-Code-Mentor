# Design Document: AI Code Mentor

## Overview

AI Code Mentor is a web-based learning platform that leverages AI to help beginner developers understand code, debug issues, and improve their programming skills. The system provides six core features: code explanation, bug detection, documentation summarization, context-aware chat assistance, auto-generated quizzes, and repository analysis.

### Architecture Philosophy

The design follows a clean three-tier architecture:
- **Presentation Layer**: React-based frontend with responsive UI
- **Application Layer**: Node.js/Express backend handling business logic and orchestration
- **Integration Layer**: AI service integration with OpenAI API

The system emphasizes:
- **Simplicity**: Minimal clicks to access features, beginner-friendly interface
- **Modularity**: Each feature is independently testable and maintainable
- **Resilience**: Graceful degradation when AI services are unavailable
- **Performance**: Caching and optimization to meet response time requirements

## Architecture

### System Components

```mermaid
graph TB
    subgraph "Frontend (React)"
        UI[User Interface]
        CodeEditor[Code Input Component]
        ChatUI[Chat Interface]
        QuizUI[Quiz Component]
        ResultDisplay[Result Display]
    end
    
    subgraph "Backend (Node.js/Express)"
        API[API Gateway]
        ExplainService[Code Explanation Service]
        BugService[Bug Detection Service]
        DocService[Documentation Service]
        ChatService[Chat Service]
        QuizService[Quiz Generation Service]
        RepoService[Repository Analysis Service]
        SessionMgr[Session Manager]
        Cache[Response Cache]
    end
    
    subgraph "External Services"
        OpenAI[OpenAI API]
        GitHub[GitHub API]
    end
    
    UI --> API
    CodeEditor --> API
    ChatUI --> API
    QuizUI --> API
    
    API --> ExplainService
    API --> BugService
    API --> DocService
    API --> ChatService
    API --> QuizService
    API --> RepoService
    
    ExplainService --> Cache
    BugService --> Cache
    DocService --> Cache
    ChatService --> SessionMgr
    QuizService --> Cache
    RepoService --> GitHub
    
    ExplainService --> OpenAI
    BugService --> OpenAI
    DocService --> OpenAI
    ChatService --> OpenAI
    QuizService --> OpenAI
    RepoService --> OpenAI
```

### Component Responsibilities

**Frontend Components**:
- **User Interface**: Main application shell, navigation, feature selection
- **Code Input Component**: Syntax-highlighted code editor with language selection
- **Chat Interface**: Conversational UI with message history and context display
- **Quiz Component**: Interactive quiz renderer with immediate feedback
- **Result Display**: Formatted display of explanations, bug reports, and analyses

**Backend Services**:
- **API Gateway**: Request routing, validation, rate limiting, error handling
- **Code Explanation Service**: Processes code snippets and generates line-by-line explanations
- **Bug Detection Service**: Analyzes code for errors, anti-patterns, and potential issues
- **Documentation Service**: Summarizes technical documentation while preserving key details
- **Chat Service**: Manages conversational context and generates contextual responses
- **Quiz Generation Service**: Creates educational quizzes from code concepts
- **Repository Analysis Service**: Fetches and analyzes repository structure and workflow
- **Session Manager**: Maintains user session state and conversation history
- **Response Cache**: Caches AI responses to improve performance and reduce API costs

## Components and Interfaces

### API Endpoints

#### Code Explanation
```
POST /api/explain
Request:
{
  "code": string,
  "language": string,
  "detailLevel": "basic" | "detailed"
}

Response:
{
  "explanations": [
    {
      "lineNumber": number,
      "code": string,
      "explanation": string,
      "concepts": string[]
    }
  ],
  "overallSummary": string
}
```

#### Bug Detection
```
POST /api/detect-bugs
Request:
{
  "code": string,
  "language": string
}

Response:
{
  "bugs": [
    {
      "lineNumber": number,
      "severity": "error" | "warning" | "info",
      "type": string,
      "description": string,
      "reasoning": string,
      "suggestedFix": string
    }
  ],
  "overallAssessment": string
}
```

#### Documentation Summarization
```
POST /api/summarize-docs
Request:
{
  "content": string,
  "url": string | null,
  "maxLength": number
}

Response:
{
  "summary": string,
  "keyPoints": string[],
  "codeExamples": string[],
  "originalLength": number,
  "summaryLength": number
}
```

#### Chat Assistant
```
POST /api/chat
Request:
{
  "message": string,
  "sessionId": string,
  "codeContext": string | null
}

Response:
{
  "reply": string,
  "sessionId": string,
  "suggestions": string[]
}

POST /api/chat/reset
Request:
{
  "sessionId": string
}

Response:
{
  "success": boolean,
  "newSessionId": string
}
```

#### Quiz Generation
```
POST /api/generate-quiz
Request:
{
  "code": string,
  "language": string,
  "questionCount": number,
  "difficulty": "beginner" | "intermediate"
}

Response:
{
  "quizId": string,
  "questions": [
    {
      "id": string,
      "type": "multiple-choice" | "true-false" | "code-completion",
      "question": string,
      "options": string[] | null,
      "correctAnswer": string,
      "explanation": string
    }
  ]
}

POST /api/quiz/submit
Request:
{
  "quizId": string,
  "answers": {
    "questionId": string,
    "answer": string
  }[]
}

Response:
{
  "score": number,
  "totalQuestions": number,
  "results": [
    {
      "questionId": string,
      "correct": boolean,
      "userAnswer": string,
      "correctAnswer": string,
      "explanation": string
    }
  ]
}
```

#### Repository Analysis
```
POST /api/analyze-repo
Request:
{
  "repoUrl": string,
  "branch": string | null
}

Response:
{
  "structure": {
    "directories": [
      {
        "path": string,
        "purpose": string
      }
    ],
    "keyFiles": [
      {
        "path": string,
        "purpose": string,
        "importance": "critical" | "important" | "supporting"
      }
    ]
  },
  "workflow": string,
  "architecture": string,
  "technologies": string[],
  "entryPoints": string[]
}
```

### Service Interfaces

#### AI Service Adapter
```typescript
interface AIServiceAdapter {
  generateCompletion(prompt: string, options: CompletionOptions): Promise<string>
  generateStructuredResponse<T>(prompt: string, schema: JSONSchema): Promise<T>
  estimateTokens(text: string): number
}

interface CompletionOptions {
  maxTokens: number
  temperature: number
  model: string
}
```

#### Cache Interface
```typescript
interface CacheService {
  get(key: string): Promise<CachedResponse | null>
  set(key: string, value: any, ttl: number): Promise<void>
  invalidate(pattern: string): Promise<void>
  generateKey(request: any): string
}

interface CachedResponse {
  data: any
  timestamp: number
  expiresAt: number
}
```

#### Session Manager Interface
```typescript
interface SessionManager {
  createSession(): Promise<Session>
  getSession(sessionId: string): Promise<Session | null>
  updateSession(sessionId: string, updates: Partial<Session>): Promise<void>
  deleteSession(sessionId: string): Promise<void>
  cleanupExpiredSessions(): Promise<number>
}

interface Session {
  id: string
  messages: Message[]
  codeContext: string | null
  createdAt: Date
  lastAccessedAt: Date
  expiresAt: Date
}

interface Message {
  role: "user" | "assistant"
  content: string
  timestamp: Date
}
```

## Data Models

### Core Domain Models

```typescript
// Code Explanation Models
interface CodeExplanation {
  explanations: LineExplanation[]
  overallSummary: string
  language: string
  timestamp: Date
}

interface LineExplanation {
  lineNumber: number
  code: string
  explanation: string
  concepts: string[]
  relatedLines: number[]
}

// Bug Detection Models
interface BugReport {
  bugs: Bug[]
  overallAssessment: string
  language: string
  timestamp: Date
}

interface Bug {
  lineNumber: number
  severity: BugSeverity
  type: string
  description: string
  reasoning: string
  suggestedFix: string
  codeSnippet: string
}

enum BugSeverity {
  ERROR = "error",
  WARNING = "warning",
  INFO = "info"
}

// Documentation Models
interface DocumentationSummary {
  summary: string
  keyPoints: string[]
  codeExamples: CodeExample[]
  originalLength: number
  summaryLength: number
  sourceUrl: string | null
  timestamp: Date
}

interface CodeExample {
  language: string
  code: string
  description: string
}

// Quiz Models
interface Quiz {
  id: string
  questions: Question[]
  language: string
  difficulty: QuizDifficulty
  createdAt: Date
}

interface Question {
  id: string
  type: QuestionType
  question: string
  options: string[] | null
  correctAnswer: string
  explanation: string
  concept: string
}

enum QuestionType {
  MULTIPLE_CHOICE = "multiple-choice",
  TRUE_FALSE = "true-false",
  CODE_COMPLETION = "code-completion"
}

enum QuizDifficulty {
  BEGINNER = "beginner",
  INTERMEDIATE = "intermediate"
}

interface QuizSubmission {
  quizId: string
  answers: Answer[]
  submittedAt: Date
}

interface Answer {
  questionId: string
  answer: string
}

interface QuizResult {
  score: number
  totalQuestions: number
  results: QuestionResult[]
}

interface QuestionResult {
  questionId: string
  correct: boolean
  userAnswer: string
  correctAnswer: string
  explanation: string
}

// Repository Analysis Models
interface RepositoryAnalysis {
  repoUrl: string
  branch: string
  structure: RepoStructure
  workflow: string
  architecture: string
  technologies: string[]
  entryPoints: string[]
  analyzedAt: Date
}

interface RepoStructure {
  directories: DirectoryInfo[]
  keyFiles: FileInfo[]
}

interface DirectoryInfo {
  path: string
  purpose: string
  fileCount: number
}

interface FileInfo {
  path: string
  purpose: string
  importance: FileImportance
  language: string | null
}

enum FileImportance {
  CRITICAL = "critical",
  IMPORTANT = "important",
  SUPPORTING = "supporting"
}

// Session Models (already defined above in interfaces)

// Request/Response Models
interface APIRequest {
  requestId: string
  timestamp: Date
  userId: string | null
  endpoint: string
}

interface APIResponse {
  requestId: string
  success: boolean
  data: any | null
  error: APIError | null
  duration: number
}

interface APIError {
  code: string
  message: string
  details: any | null
}
```

### Database Schema

The system uses a lightweight approach with minimal persistent storage:

**Sessions Table** (Redis/In-Memory):
```
sessions {
  id: string (PK)
  messages: json
  code_context: text
  created_at: timestamp
  last_accessed_at: timestamp
  expires_at: timestamp
}
```

**Cache Table** (Redis):
```
cache {
  key: string (PK)
  value: json
  expires_at: timestamp
}
```

**Optional Analytics Table** (PostgreSQL - if analytics needed):
```
requests {
  id: uuid (PK)
  endpoint: string
  language: string
  response_time: integer
  success: boolean
  error_code: string
  created_at: timestamp
}
```

## Technology Stack

### Frontend
- **Framework**: React 18 with TypeScript
- **UI Library**: Material-UI (MUI) for consistent, accessible components
- **Code Editor**: Monaco Editor (VS Code's editor) for syntax highlighting
- **State Management**: React Context API + React Query for server state
- **HTTP Client**: Axios with interceptors for error handling
- **Styling**: CSS Modules + MUI theming

### Backend
- **Runtime**: Node.js 18+
- **Framework**: Express.js with TypeScript
- **Validation**: Zod for request/response validation
- **Session Storage**: Redis for fast session management
- **Cache**: Redis with TTL-based expiration
- **HTTP Client**: Axios for external API calls
- **Rate Limiting**: express-rate-limit
- **Security**: helmet, cors, express-validator

### AI Integration
- **Primary AI Service**: OpenAI API (GPT-4 or GPT-3.5-turbo)
- **Fallback Strategy**: Graceful degradation with cached responses
- **Prompt Engineering**: Structured prompts with few-shot examples

### External Services
- **Repository Access**: GitHub API for repository analysis
- **Monitoring**: Optional integration with logging services

### Development Tools
- **Package Manager**: npm or yarn
- **Build Tool**: Vite for frontend, tsc for backend
- **Testing**: Jest for unit tests, Playwright for E2E tests
- **Linting**: ESLint + Prettier
- **Type Checking**: TypeScript strict mode

### Deployment
- **Frontend Hosting**: Vercel, Netlify, or AWS S3 + CloudFront
- **Backend Hosting**: AWS Lambda + API Gateway, or containerized on AWS ECS
- **Redis**: AWS ElastiCache or Redis Cloud
- **Environment**: Separate dev, staging, production environments

## Implementation Details

### AI Prompt Engineering

Each feature requires carefully crafted prompts to ensure consistent, high-quality responses:

**Code Explanation Prompt Template**:
```
You are an expert programming tutor explaining code to a beginner.

Code ({{language}}):
{{code}}

Provide a line-by-line explanation in simple language. For each line or logical block:
1. Quote the code
2. Explain what it does in plain English
3. Identify key concepts (e.g., "loop", "function call", "variable declaration")
4. Mention how it relates to other lines if relevant

Format your response as JSON:
{
  "explanations": [
    {
      "lineNumber": 1,
      "code": "...",
      "explanation": "...",
      "concepts": ["..."]
    }
  ],
  "overallSummary": "..."
}
```

**Bug Detection Prompt Template**:
```
You are an expert code reviewer analyzing code for bugs and issues.

Code ({{language}}):
{{code}}

Analyze this code for:
1. Syntax errors
2. Logical errors
3. Common anti-patterns
4. Potential runtime issues
5. Best practice violations

For each issue found, provide:
- Line number
- Severity (error/warning/info)
- Type of issue
- Clear description
- Reasoning why it's problematic
- Suggested fix

Format as JSON following the Bug schema.
```

### Caching Strategy

To meet performance requirements and reduce API costs:

1. **Cache Key Generation**: Hash of (endpoint + request parameters + language)
2. **TTL by Feature**:
   - Code explanations: 24 hours (code explanations are deterministic)
   - Bug detection: 12 hours
   - Documentation summaries: 48 hours (docs change infrequently)
   - Quiz generation: 6 hours (allow some variation)
   - Repository analysis: 1 hour (repos change frequently)
3. **Cache Invalidation**: Manual invalidation via admin endpoint if needed
4. **Cache Miss Handling**: Fetch from AI API, store in cache, return to user

### Error Handling

**Error Categories**:
1. **Validation Errors** (400): Invalid input format, missing required fields
2. **Rate Limit Errors** (429): User exceeded request quota
3. **AI Service Errors** (502): OpenAI API unavailable or timeout
4. **Server Errors** (500): Unexpected internal errors

**Error Response Format**:
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid programming language specified",
    "details": {
      "field": "language",
      "provided": "unknown",
      "allowed": ["python", "javascript", "java", "cpp", "go"]
    }
  }
}
```

**Graceful Degradation**:
- If AI service is down, return cached response with warning
- If cache is empty, return user-friendly error with retry suggestion
- Log all errors for monitoring and debugging

### Rate Limiting

To prevent abuse and manage costs:
- **Anonymous users**: 10 requests per hour per IP
- **Authenticated users** (future): 100 requests per hour per user
- **Rate limit headers**: Include X-RateLimit-Limit, X-RateLimit-Remaining, X-RateLimit-Reset

### Input Validation

**Code Snippet Validation**:
- Maximum length: 10,000 characters (approximately 500 lines)
- Allowed languages: python, javascript, typescript, java, cpp, c, go, rust, ruby, php
- Sanitize input to prevent injection attacks

**Documentation Validation**:
- Maximum length: 50,000 characters (approximately 5,000 words)
- URL validation: Must be valid HTTP/HTTPS URL
- Content type: Text or markdown only

**Repository URL Validation**:
- Must be valid GitHub URL format
- Public repositories only (no authentication in v1)
- Maximum 100 files analyzed

### Session Management

**Session Lifecycle**:
1. **Creation**: Generate UUID on first chat request
2. **Storage**: Store in Redis with 30-minute TTL
3. **Access**: Extend TTL on each request
4. **Cleanup**: Background job removes expired sessions every 5 minutes

**Session Context**:
- Store last 10 messages (5 user + 5 assistant)
- Store optional code context (last submitted code snippet)
- Limit total context to 4,000 tokens to fit in AI prompt

### Performance Optimization

**Frontend**:
- Code splitting by feature
- Lazy loading of Monaco Editor
- Debounced input for real-time features
- Optimistic UI updates

**Backend**:
- Connection pooling for Redis
- Parallel processing where possible (e.g., analyzing multiple files)
- Streaming responses for long-running operations
- Compression for API responses

**AI Integration**:
- Batch similar requests when possible
- Use cheaper models (GPT-3.5) for simple tasks
- Use GPT-4 only for complex analysis (repository analysis, bug detection)
- Token optimization in prompts



## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Code Explanation Properties

**Property 1: Multi-language support**
*For any* supported programming language identifier (python, javascript, typescript, java, cpp, c, go, rust, ruby, php), the system should accept code explanation requests and return a valid response without language-related errors.
**Validates: Requirements 1.1, 2.5**

**Property 2: Complete line coverage**
*For any* code snippet, the explanation response should contain at least one explanation entry for each non-empty line or logical block in the input code.
**Validates: Requirements 1.2**

**Property 3: Concept identification**
*For any* code snippet explanation, each line explanation should include a non-empty concepts array identifying programming concepts present in that line.
**Validates: Requirements 1.4**

### Bug Detection Properties

**Property 4: Bug report structure conformance**
*For any* code snippet submitted for bug detection, the response should conform to the Bug_Report schema with a bugs array and overallAssessment field.
**Validates: Requirements 2.2**

**Property 5: Bug completeness**
*For any* bug report containing one or more bugs, each bug should have non-empty reasoning and suggestedFix fields.
**Validates: Requirements 2.3**

### Documentation Summarization Properties

**Property 6: Input format acceptance**
*For any* documentation input provided as either a text string or a valid HTTP/HTTPS URL, the system should accept and process the request without format-related errors.
**Validates: Requirements 3.1**

**Property 7: Summary completeness**
*For any* documentation input, the response should contain a non-empty summary field and a non-empty keyPoints array.
**Validates: Requirements 3.2**

**Property 8: Length reduction**
*For any* documentation input, the summaryLength should be strictly less than the originalLength, ideally by at least 50%.
**Validates: Requirements 3.5**

### Chat Assistant Properties

**Property 9: Session message persistence**
*For any* sequence of chat messages sent within the same session, retrieving the session should return all messages in chronological order.
**Validates: Requirements 4.2**

**Property 10: Session reset creates new context**
*For any* session, calling the reset endpoint should create a new session ID and the new session should have an empty message history.
**Validates: Requirements 4.5**

**Property 11: Session TTL enforcement**
*For any* session created with a 30-minute TTL, the session should be retrievable at any time before the expiration time and should not be retrievable after expiration.
**Validates: Requirements 9.3**

### Quiz Generation Properties

**Property 12: Quiz generation completeness**
*For any* code snippet submitted for quiz generation, the response should contain a non-empty questions array with at least one question.
**Validates: Requirements 5.1**

**Property 13: Question type variety**
*For any* generated quiz with 3 or more questions, the quiz should contain at least two different question types (multiple-choice, true-false, or code-completion).
**Validates: Requirements 5.2**

**Property 14: Quiz submission feedback**
*For any* quiz submission, the response should include a results array where each result indicates whether the answer was correct or incorrect.
**Validates: Requirements 5.3**

**Property 15: Incorrect answer explanations**
*For any* quiz submission containing at least one incorrect answer, the results should include non-empty explanations for all incorrectly answered questions.
**Validates: Requirements 5.5**

### Repository Analysis Properties

**Property 16: Repository URL acceptance**
*For any* valid GitHub repository URL (format: https://github.com/{owner}/{repo}), the system should accept and process the analysis request.
**Validates: Requirements 6.1**

**Property 17: Repository analysis structure completeness**
*For any* repository analysis response, the structure should contain non-empty directories and keyFiles arrays, and non-empty workflow and architecture fields.
**Validates: Requirements 6.2, 6.3, 6.4**

### Error Handling Properties

**Property 18: Error response structure**
*For any* request that results in an error (validation failure, rate limit, service unavailable), the response should contain an error object with non-empty code and message fields.
**Validates: Requirements 8.3**

### Input Validation Properties

**Property 19: Invalid input rejection**
*For any* request with invalid input (missing required fields, wrong data types, values out of allowed range), the system should reject the request with a 400 status code and a descriptive error message.
**Validates: Requirements 9.4**

**Property 20: Code length limits**
*For any* code snippet exceeding 10,000 characters, the system should reject the request with a validation error indicating the maximum allowed length.
**Validates: Requirements 9.4**

**Property 21: Injection attack prevention**
*For any* input containing common injection attack patterns (SQL injection syntax, XSS script tags, command injection characters), the system should either sanitize the input or reject the request with a security error.
**Validates: Requirements 10.3**

### Data Privacy Properties

**Property 22: Transient code storage**
*For any* code snippet processed by the system, the code should not be found in persistent storage (database) after the cache TTL expires, unless the user has explicitly opted in to storage.
**Validates: Requirements 10.1**

## Error Handling

### Error Categories and Responses

**Validation Errors (400 Bad Request)**:
- Missing required fields
- Invalid data types
- Values out of allowed range
- Unsupported programming language
- Code snippet too long
- Invalid URL format

Example:
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Code snippet exceeds maximum length of 10,000 characters",
    "details": {
      "field": "code",
      "maxLength": 10000,
      "providedLength": 15000
    }
  }
}
```

**Authentication Errors (401 Unauthorized)** - Future:
- Invalid or expired API key
- Missing authentication token

**Rate Limit Errors (429 Too Many Requests)**:
- User exceeded request quota
- Include retry-after header

Example:
```json
{
  "success": false,
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "You have exceeded the rate limit of 10 requests per hour",
    "details": {
      "limit": 10,
      "remaining": 0,
      "resetAt": "2024-01-15T15:30:00Z"
    }
  }
}
```

**Service Unavailable Errors (502 Bad Gateway)**:
- AI API timeout
- AI API unavailable
- External service failure

Example:
```json
{
  "success": false,
  "error": {
    "code": "AI_SERVICE_UNAVAILABLE",
    "message": "The AI service is temporarily unavailable. Please try again in a few moments.",
    "details": {
      "retryAfter": 30,
      "cachedResponse": false
    }
  }
}
```

**Internal Server Errors (500 Internal Server Error)**:
- Unexpected exceptions
- Database connection failures
- Configuration errors

Example:
```json
{
  "success": false,
  "error": {
    "code": "INTERNAL_ERROR",
    "message": "An unexpected error occurred. Please try again later.",
    "details": {
      "requestId": "req_abc123"
    }
  }
}
```

### Error Handling Strategy

**Graceful Degradation**:
1. **AI Service Failure**: 
   - Check cache for similar recent request
   - If cache hit, return cached response with warning flag
   - If cache miss, return error with retry suggestion
   - Log failure for monitoring

2. **Rate Limit Exceeded**:
   - Return clear error message with reset time
   - Suggest upgrading to authenticated tier (future)
   - Do not process request

3. **Invalid Input**:
   - Return specific validation error
   - Include which field failed and why
   - Provide example of valid input
   - Do not process request

4. **Session Expired**:
   - Return error indicating session not found
   - Suggest creating new session
   - Do not lose user's current message

**Error Logging**:
- Log all errors with request ID for traceability
- Include stack traces for 500 errors
- Track error rates by endpoint and error type
- Alert on error rate spikes

**User-Facing Error Messages**:
- Use clear, non-technical language
- Explain what went wrong
- Suggest corrective action
- Avoid exposing internal implementation details
- Include request ID for support inquiries

## Testing Strategy

### Dual Testing Approach

The system requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests**: Verify specific examples, edge cases, and error conditions
- Specific code snippets with known expected outputs
- Edge cases (empty input, maximum length input, special characters)
- Error conditions (invalid language, malformed JSON, missing fields)
- Integration points between components
- Mock external dependencies (OpenAI API, GitHub API)

**Property-Based Tests**: Verify universal properties across all inputs
- Generate random valid inputs and verify properties hold
- Test invariants that should always be true
- Validate schema conformance across many examples
- Ensure error handling works for all invalid input types
- Minimum 100 iterations per property test

### Property-Based Testing Configuration

**Testing Library**: Use **fast-check** for JavaScript/TypeScript property-based testing

**Test Configuration**:
```typescript
import fc from 'fast-check';

// Example property test
describe('Code Explanation Service', () => {
  it('Property 1: Multi-language support', () => {
    // Feature: ai-code-mentor, Property 1: Multi-language support
    fc.assert(
      fc.property(
        fc.constantFrom('python', 'javascript', 'typescript', 'java', 'cpp', 'c', 'go', 'rust', 'ruby', 'php'),
        fc.string({ minLength: 1, maxLength: 1000 }),
        async (language, code) => {
          const response = await explainCode({ code, language });
          expect(response.success).toBe(true);
          expect(response.error).toBeNull();
        }
      ),
      { numRuns: 100 }
    );
  });

  it('Property 2: Complete line coverage', () => {
    // Feature: ai-code-mentor, Property 2: Complete line coverage
    fc.assert(
      fc.property(
        fc.string({ minLength: 1, maxLength: 1000 }),
        async (code) => {
          const nonEmptyLines = code.split('\n').filter(line => line.trim().length > 0).length;
          const response = await explainCode({ code, language: 'python' });
          expect(response.data.explanations.length).toBeGreaterThanOrEqual(nonEmptyLines);
        }
      ),
      { numRuns: 100 }
    );
  });
});
```

**Test Organization**:
- Group tests by feature (code explanation, bug detection, etc.)
- Each correctness property maps to exactly one property-based test
- Tag each test with feature name and property number in comments
- Use descriptive test names matching property titles

**Generators for Domain Objects**:
```typescript
// Custom generators for domain-specific data
const codeSnippetArbitrary = fc.string({ minLength: 1, maxLength: 10000 });
const languageArbitrary = fc.constantFrom('python', 'javascript', 'typescript', 'java');
const githubUrlArbitrary = fc.string().map(s => `https://github.com/user/${s}`);
const sessionIdArbitrary = fc.uuid();
```

### Unit Testing Strategy

**Test Coverage Goals**:
- 80% code coverage minimum
- 100% coverage for critical paths (validation, error handling)
- All API endpoints tested
- All service methods tested

**Key Unit Test Areas**:

1. **API Endpoint Tests**:
   - Valid requests return expected response structure
   - Invalid requests return appropriate error codes
   - Rate limiting works correctly
   - Request validation catches all invalid inputs

2. **Service Layer Tests**:
   - Each service method handles valid inputs correctly
   - Services handle AI API failures gracefully
   - Cache hits return cached data
   - Cache misses fetch from AI API

3. **Integration Tests**:
   - End-to-end flow for each feature
   - Session management across multiple requests
   - Error propagation from services to API layer
   - External API mocking (OpenAI, GitHub)

4. **Edge Case Tests**:
   - Empty code snippets
   - Maximum length inputs
   - Special characters and Unicode
   - Malformed JSON
   - Concurrent requests to same session

### Testing Tools

- **Unit Testing**: Jest with TypeScript support
- **Property Testing**: fast-check
- **API Testing**: Supertest for HTTP endpoint testing
- **Mocking**: Jest mocks for external services
- **E2E Testing**: Playwright for frontend integration tests
- **Coverage**: Istanbul/nyc for coverage reporting

### Continuous Integration

- Run all tests on every commit
- Fail build if tests fail or coverage drops below threshold
- Run property tests with 100 iterations in CI
- Run extended property tests (1000 iterations) nightly
- Monitor test execution time and optimize slow tests

### Test Data Management

- Use factories for creating test objects
- Avoid hardcoded test data where possible
- Use property-based testing to discover edge cases
- Keep example-based tests for regression prevention
- Document any test data that represents real-world scenarios
