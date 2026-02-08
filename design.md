# Design Document: Yojana Mitra - AI-Powered Voice Government Scheme Navigator

## Overview

Yojana Mitra is a cloud-native, AWS-first Progressive Web Application (PWA) that helps rural Indian citizens discover and apply for government welfare schemes. The system leverages AWS services for enterprise-grade performance and reliability, with intelligent fallback to free alternatives to ensure zero-cost operation when needed.

The architecture follows a modular, interface-based design that allows seamless switching between AWS services and free alternatives based on cost constraints, availability, and usage patterns. This approach ensures the system can impress with AWS capabilities while maintaining accessibility through free-tier operation.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer (Browser)"
        UI[React PWA]
        SW[Service Worker]
        Cache[IndexedDB Cache]
    end
    
    subgraph "AWS Edge Layer"
        CF[CloudFront CDN]
        S3[S3 Static Hosting]
    end
    
    subgraph "AWS Application Layer"
        AG[API Gateway]
        Lambda[Lambda Functions]
    end
    
    subgraph "AWS AI/ML Layer - Primary"
        Transcribe[Amazon Transcribe]
        Bedrock[Amazon Bedrock]
        Polly[Amazon Polly]
        Translate[Amazon Translate]
    end
    
    subgraph "AWS Data Layer"
        DDB[DynamoDB]
        S3Data[S3 Scheme Data]
    end
    
    subgraph "Fallback Layer - Free Alternatives" 
        WSA[Web Speech API]
        GAI[Google AI Studio]
        HF[Hugging Face]
        Vercel[Vercel/Netlify]
    end
    
    UI --> SW
    SW --> CF
    CF --> S3
    UI --> AG
    AG --> Lambda
    
    Lambda --> Transcribe
    Lambda --> Bedrock
    Lambda --> Polly
    Lambda --> DDB
    Lambda --> S3Data
    
    %% Fallback paths (dashed)
    Lambda -.-> WSA
    Lambda -.-> GAI
    Lambda -.-> HF
    SW -.-> Vercel
    
    Cache --> SW
```

### Technology Stack

| Component | Primary (AWS) | Fallback (Free) | Justification |
|-----------|---------------|-----------------|---------------|
| Speech-to-Text | Amazon Transcribe | Web Speech API | Transcribe offers superior accuracy for Indian languages; Web Speech API provides zero-cost fallback |
| AI/LLM Processing | Amazon Bedrock (Claude 3.5) | Google AI Studio/Puter.js | Bedrock provides enterprise-grade AI; Free alternatives ensure cost control |
| Text-to-Speech | Amazon Polly | Web Speech API | Polly's neural voices offer natural Indian accents; Browser TTS as universal fallback |
| Hosting/CDN | CloudFront + S3 | Vercel/Netlify | AWS provides global edge network; Free hosting for development/demo |
| Database | DynamoDB | IndexedDB/localStorage | DynamoDB offers serverless scaling; Local storage for offline-first operation |
| Compute | Lambda + API Gateway | Vercel/Netlify Functions | AWS Lambda provides enterprise scaling; Free functions for basic operations |
| Translation | Amazon Translate | Google Translate API | AWS Translate optimized for Indian languages; Google as fallback |

### Modularity Principle

The system implements interface-based design with configuration-driven service selection:

```javascript
// Service configuration with fallback chain
const serviceConfig = {
  speechToText: {
    primary: 'aws-transcribe',
    fallback: 'web-speech-api',
    costThreshold: 50 // minutes per month
  },
  aiProcessing: {
    primary: 'aws-bedrock',
    fallback: 'google-ai-studio',
    costThreshold: 100 // requests per day
  },
  textToSpeech: {
    primary: 'aws-polly',
    fallback: 'web-speech-api',
    costThreshold: 1000000 // characters per month
  }
}
```

## Components and Interfaces

### 1. Voice Interface Component

**Responsibilities:**
- Manage speech-to-text and text-to-speech operations
- Handle service switching between AWS and free alternatives
- Provide language detection and multi-language support
- Manage audio quality and error handling

#### Primary Implementation (AWS)
```javascript
interface AWSVoiceInterface {
  transcribeAudio(audioBlob: Blob, language: string): Promise<string>
  synthesizeSpeech(text: string, language: string, voice: string): Promise<AudioBuffer>
  detectLanguage(audioBlob: Blob): Promise<string>
}
```

**AWS Services Used:**
- Amazon Transcribe for speech-to-text (60 min/month free)
- Amazon Polly for text-to-speech (5M chars/month free)
- Amazon Translate for language detection

#### Fallback Implementation (Free)
```javascript
interface FreeVoiceInterface {
  webSpeechRecognition(language: string): Promise<string>
  browserTextToSpeech(text: string, language: string): Promise<void>
  detectLanguageLocal(text: string): string
}
```

**Free Services Used:**
- Web Speech API (browser native)
- SpeechSynthesis API (browser native)
- Local language detection algorithms

#### Switching Logic
```javascript
class VoiceInterface {
  async processVoice(audio: Blob): Promise<string> {
    try {
      if (this.withinAWSLimits() && this.config.useAWS) {
        return await this.awsTranscribe(audio)
      }
    } catch (error) {
      console.log('AWS Transcribe failed, switching to Web Speech API')
    }
    return await this.webSpeechAPI(audio)
  }
}
```

### 2. AI Processing Engine

**Responsibilities:**
- Process natural language queries using LLM
- Extract user context and entities
- Generate conversational responses
- Handle service switching between AWS Bedrock and free alternatives

#### Primary Implementation (AWS Bedrock)
```javascript
interface AWSAIEngine {
  processQuery(text: string, context: UserContext): Promise<AIResponse>
  extractEntities(text: string): Promise<UserContext>
  generateResponse(schemes: Scheme[], context: UserContext): Promise<string>
}
```

**AWS Bedrock Integration:**
- Claude 3.5 Sonnet for complex reasoning
- Custom prompts optimized for Indian government schemes
- Cost monitoring and automatic fallback

**Example Bedrock Prompt:**
```
You are an AI assistant helping rural Indian citizens find government welfare schemes. 
The user has described their situation: "{user_input}"

Extract the following information:
- Annual income (in INR)
- Family size and composition
- Location (state, district)
- Occupation
- Land ownership details
- Age and gender

Respond in simple Hindi/English mix commonly used in rural India.
```

#### Fallback Implementation (Free AI)
```javascript
interface FreeAIEngine {
  processWithGoogleAI(text: string): Promise<AIResponse>
  processWithHuggingFace(text: string): Promise<AIResponse>
  processWithPuterJS(text: string): Promise<AIResponse>
}
```

**Free AI Services:**
- Google AI Studio (Gemini) - free tier
- Hugging Face Inference API - free tier
- Puter.js - completely free, local processing

#### Switching Logic
```javascript
class AIEngine {
  async processQuery(text: string): Promise<AIResponse> {
    // Try AWS Bedrock first
    if (this.withinCostLimits() && this.config.useAWS) {
      try {
        return await this.bedrockProcess(text)
      } catch (error) {
        this.logFallback('bedrock-to-google', error)
      }
    }
    
    // Fallback chain: Google AI Studio -> Hugging Face -> Puter.js
    return await this.fallbackChain(text)
  }
}
```

### 3. Data Management Layer

**Responsibilities:**
- Manage scheme database storage and retrieval
- Handle user session data
- Provide offline-first data access
- Synchronize between AWS and local storage

#### Primary Implementation (AWS)
```javascript
interface AWSDataManager {
  getSchemes(filters: SchemeFilters): Promise<Scheme[]>
  saveUserSession(session: UserSession): Promise<void>
  syncSchemeUpdates(): Promise<void>
}
```

**AWS Services Used:**
- DynamoDB for user sessions and real-time data
- S3 for scheme database JSON files
- CloudFront for global content delivery

#### Fallback Implementation (Local)
```javascript
interface LocalDataManager {
  getCachedSchemes(filters: SchemeFilters): Promise<Scheme[]>
  saveToIndexedDB(data: any): Promise<void>
  syncWhenOnline(): Promise<void>
}
```

**Local Storage:**
- IndexedDB for structured scheme data
- localStorage for user preferences
- Service Worker cache for static assets

#### Switching Logic
```javascript
class DataManager {
  async getSchemes(filters: SchemeFilters): Promise<Scheme[]> {
    if (navigator.onLine && this.config.useAWS) {
      try {
        const schemes = await this.dynamoDBQuery(filters)
        await this.cacheLocally(schemes) // Always cache for offline
        return schemes
      } catch (error) {
        console.log('DynamoDB unavailable, using local cache')
      }
    }
    return await this.getFromIndexedDB(filters)
  }
}
```

### 4. Eligibility Processing Engine

**Responsibilities:**
- Match user context to scheme eligibility criteria
- Rank schemes by relevance and benefit
- Handle complex multi-criteria evaluation
- Provide eligibility explanations

#### Primary Implementation (AWS Lambda)
```javascript
interface AWSEligibilityEngine {
  matchSchemes(context: UserContext): Promise<SchemeMatch[]>
  rankByRelevance(matches: SchemeMatch[]): SchemeMatch[]
  explainEligibility(scheme: Scheme, context: UserContext): Promise<string>
}
```

**AWS Lambda Functions:**
- Serverless scheme matching logic
- Integration with Bedrock for complex reasoning
- DynamoDB queries for real-time scheme data

#### Fallback Implementation (Client-side)
```javascript
interface ClientEligibilityEngine {
  matchSchemesLocally(context: UserContext): Promise<SchemeMatch[]>
  simpleRanking(matches: SchemeMatch[]): SchemeMatch[]
  basicExplanation(scheme: Scheme): string
}
```

**Client-side Processing:**
- JavaScript-based rule engine
- Cached scheme data processing
- Simplified matching algorithms

### 5. Application Guide Generator

**Responsibilities:**
- Create personalized application instructions
- Generate document checklists
- Format guidance for voice delivery
- Handle multi-language output

#### Primary Implementation (AWS)
```javascript
interface AWSGuideGenerator {
  generateGuide(scheme: Scheme, context: UserContext): Promise<ApplicationGuide>
  createSSMLOutput(guide: ApplicationGuide): Promise<string>
  generatePDFChecklist(documents: Document[]): Promise<Buffer>
}
```

**AWS Integration:**
- Lambda functions for guide generation
- Polly SSML formatting for natural speech
- S3 storage for generated documents

#### Fallback Implementation (Client-side)
```javascript
interface ClientGuideGenerator {
  generateBasicGuide(scheme: Scheme): ApplicationGuide
  formatForBrowserTTS(guide: ApplicationGuide): string
  createHTMLChecklist(documents: Document[]): string
}
```

## Data Models

### User Context Model
```javascript
interface UserContext {
  demographics: {
    age: number
    gender: 'male' | 'female' | 'other'
    maritalStatus: 'single' | 'married' | 'widowed'
    familySize: number
    children: number
    elderlyMembers: number
  }
  economic: {
    annualIncome: number
    occupation: string
    employmentType: 'employed' | 'self-employed' | 'unemployed'
    landOwnership: {
      hasLand: boolean
      landSize?: number // in acres
      landType?: 'agricultural' | 'residential' | 'commercial'
    }
    bankAccount: boolean
    bplCard: boolean
  }
  location: {
    state: string
    district: string
    block?: string
    village?: string
    pincode: string
    isRural: boolean
  }
  documents: {
    aadhar: boolean
    panCard: boolean
    rationCard: boolean
    incomeCertificate: boolean
    casteCertificate?: boolean
  }
  preferences: {
    language: string
    communicationMode: 'voice' | 'text'
    assistanceLevel: 'basic' | 'detailed'
  }
}
```

### Scheme Model
```javascript
interface Scheme {
  id: string
  name: {
    english: string
    hindi: string
    regional?: Record<string, string>
  }
  description: {
    english: string
    hindi: string
    regional?: Record<string, string>
  }
  eligibility: {
    age?: { min?: number, max?: number }
    income?: { max: number, currency: 'INR' }
    gender?: 'male' | 'female' | 'any'
    maritalStatus?: string[]
    occupation?: string[]
    location?: {
      states?: string[]
      districts?: string[]
      rural?: boolean
      urban?: boolean
    }
    documents: {
      required: string[]
      optional: string[]
    }
    family?: {
      maxSize?: number
      minChildren?: number
      maxChildren?: number
    }
    land?: {
      maxSize?: number
      landType?: string[]
    }
    other?: Record<string, any>
  }
  benefits: {
    type: 'monetary' | 'subsidy' | 'service' | 'goods'
    amount?: number
    description: {
      english: string
      hindi: string
      regional?: Record<string, string>
    }
  }
  application: {
    process: {
      english: string[]
      hindi: string[]
      regional?: Record<string, string[]>
    }
    documents: string[]
    deadlines?: {
      type: 'rolling' | 'fixed' | 'seasonal'
      date?: string
      period?: string
    }
    contactInfo: {
      office: string
      phone?: string
      website?: string
      address: string
    }
  }
  metadata: {
    ministry: string
    launchDate: string
    lastUpdated: string
    status: 'active' | 'suspended' | 'closed'
    popularity: number
    successRate: number
  }
}
```

### AI Response Model
```javascript
interface AIResponse {
  intent: 'scheme_inquiry' | 'eligibility_check' | 'application_help' | 'general_info'
  extractedContext: Partial<UserContext>
  confidence: number
  response: {
    text: string
    language: string
    followUpQuestions?: string[]
  }
  suggestedSchemes?: string[]
  needsMoreInfo: boolean
  missingFields?: string[]
}
```

### Application Guide Model
```javascript
interface ApplicationGuide {
  schemeId: string
  personalizedSteps: {
    step: number
    description: string
    documents: string[]
    timeline: string
    tips: string[]
  }[]
  documentChecklist: {
    document: string
    required: boolean
    whereToGet: string
    validityPeriod?: string
  }[]
  deadlines: {
    type: string
    date: string
    description: string
  }[]
  contactInfo: {
    primaryContact: string
    alternateContacts: string[]
    helplineNumbers: string[]
  }
  estimatedTimeline: string
  successTips: string[]
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Based on the requirements analysis, the following properties ensure the system behaves correctly across all valid inputs and scenarios:

### Property 1: Multilingual Voice Processing
*For any* supported Indian language (Hindi, Tamil, Telugu, Bengali, Marathi, Gujarati, Kannada, Malayalam, Punjabi, Odia, Assamese, Urdu), when audio input is provided in that language, the Voice_Interface should correctly capture, process, and respond in the same language, including handling code-mixing between Hindi and English.
**Validates: Requirements 1.1, 7.1, 7.5**

### Property 2: Comprehensive Entity Extraction
*For any* natural language description of a user's situation, the Eligibility_Engine should extract all relevant entities (income, family size, age, occupation, land ownership, location) and correctly map unstructured descriptions to structured scheme criteria.
**Validates: Requirements 2.1, 2.4**

### Property 3: Complete Scheme Matching
*For any* valid user context, the Eligibility_Engine should evaluate it against all available schemes in the database and return matches ranked by relevance and benefit amount, including partial matches with guidance for eligibility.
**Validates: Requirements 3.1, 3.2, 3.3**

### Property 4: Intelligent Error Handling and Guidance
*For any* unclear, incomplete, or conflicting user input, the system should provide helpful guidance, request clarification or missing information, and adapt processing (such as audio sensitivity) without judgment or system failure.
**Validates: Requirements 1.2, 2.2, 2.3, 9.2, 9.4**

### Property 5: Offline-First Functionality
*For any* network connectivity state (online, offline, limited bandwidth), the Voice_Navigator should continue processing queries using cached data when offline, queue inputs during disconnection, sync updates when reconnected, and compress data transfers efficiently.
**Validates: Requirements 1.4, 6.1, 6.2, 6.4, 6.5**

### Property 6: Language Consistency and Adaptation
*For any* conversation session, once a language is detected or selected, the Voice_Interface should maintain that language consistently throughout the session while allowing seamless switching when explicitly requested by the user.
**Validates: Requirements 7.2, 7.3, 7.4**

### Property 7: Personalized Application Guidance
*For any* selected scheme and user context, the Application_Generator should create personalized instructions, complete document checklists, highlight deadlines, include contact information, and recommend the most accessible application channel for the user's location.
**Validates: Requirements 5.1, 5.2, 5.3, 5.4, 5.5**

### Property 8: Data Privacy and Security
*For any* personal information processed by the system, it should be handled locally without external transmission, encrypted during temporary storage, deleted after sessions, and anonymized in any analytics while maintaining transparency about data usage.
**Validates: Requirements 8.1, 8.2, 8.4**

### Property 9: Performance and Responsiveness
*For any* user query or system operation, voice queries should receive initial responses within 3 seconds, detailed guidance should complete within 10 seconds, and the system should gracefully degrade performance under high load rather than failing completely.
**Validates: Requirements 10.1, 10.2, 10.4**

### Property 10: Content Segmentation and Accessibility
*For any* long explanation or response, the Voice_Interface should break content into digestible segments with appropriate pauses, use simple everyday language avoiding jargon, and present multiple schemes in relevance order with brief descriptions.
**Validates: Requirements 4.2, 4.3, 4.5**

### Property 11: Scheme Rule Processing and Updates
*For any* scheme with complex eligibility rules (income thresholds, family composition, geographic restrictions), the Eligibility_Engine should correctly process all criteria, and when scheme rules are updated, immediately reflect changes in subsequent matching operations.
**Validates: Requirements 3.4, 3.5**

### Property 12: Audio Processing and Chunking
*For any* audio input longer than 30 seconds, the Voice_Interface should automatically process it in manageable chunks while maintaining context continuity and handling various audio quality levels appropriately.
**Validates: Requirements 1.3**

## Error Handling

### AWS Service Fallback Scenarios

#### Amazon Transcribe Failures
- **Quota Exceeded**: Automatic switch to Web Speech API
- **Service Unavailable**: Retry with exponential backoff, then fallback
- **Poor Audio Quality**: Enhanced preprocessing before retry
- **Language Not Supported**: Fallback to Hindi or English detection

```javascript
async handleTranscribeError(error, audioBlob) {
  if (error.code === 'QuotaExceeded') {
    this.switchToWebSpeechAPI()
    return await this.webSpeechRecognition(audioBlob)
  }
  // Other error handling...
}
```

#### Amazon Bedrock Failures
- **Cost Limit Reached**: Switch to Google AI Studio
- **Rate Limiting**: Queue requests with backoff
- **Model Unavailable**: Fallback to Hugging Face Inference API
- **Context Too Long**: Chunk input and process separately

```javascript
async handleBedrockError(error, query) {
  switch(error.code) {
    case 'ThrottlingException':
      await this.exponentialBackoff()
      return await this.retryBedrock(query)
    case 'CostLimitExceeded':
      return await this.googleAIStudio(query)
    default:
      return await this.huggingFaceFallback(query)
  }
}
```

#### Amazon Polly Failures
- **Character Limit Exceeded**: Switch to browser SpeechSynthesis
- **Voice Not Available**: Fallback to default voice
- **Network Issues**: Cache common responses locally
- **SSML Errors**: Strip SSML tags and use plain text

#### DynamoDB Failures
- **Throttling**: Implement exponential backoff
- **Connection Issues**: Switch to IndexedDB cache
- **Capacity Exceeded**: Optimize queries, use local storage
- **Data Corruption**: Validate and repair from S3 backup

#### Lambda Cold Starts
- **Warming Strategy**: Scheduled CloudWatch events
- **Timeout Handling**: Client-side processing fallback
- **Memory Issues**: Optimize function size and dependencies
- **Concurrent Execution Limits**: Queue management

### Network and Connectivity Errors
- **Offline Mode**: Full functionality using cached data
- **Slow Networks**: Progressive loading, compression
- **Intermittent Connectivity**: Request queuing and retry
- **CDN Failures**: Direct S3 access fallback

### Data Consistency Errors
- **Cache Invalidation**: Smart cache refresh strategies
- **Sync Conflicts**: Last-write-wins with user confirmation
- **Schema Changes**: Backward compatibility handling
- **Partial Updates**: Transaction-like operations with rollback

## Testing Strategy

### Dual Testing Approach

The testing strategy employs both unit tests and property-based tests to ensure comprehensive coverage:

**Unit Tests** focus on:
- Specific examples of voice processing in each supported language
- Edge cases for entity extraction (empty input, malformed data)
- Integration points between components (Voice Interface ↔ AI Engine)
- Error conditions and recovery scenarios
- Accessibility features and visual elements

**Property-Based Tests** focus on:
- Universal properties that hold across all valid inputs
- Comprehensive input coverage through randomization
- Invariants that must be preserved across operations
- Round-trip properties for data serialization/deserialization
- Performance characteristics under varying loads

### Property-Based Testing Configuration

**Framework**: fast-check (JavaScript property-based testing library)
**Test Configuration**:
- Minimum 100 iterations per property test
- Custom generators for Indian language text, user contexts, and scheme data
- Shrinking enabled for minimal counterexample discovery
- Timeout configuration for performance properties

**Property Test Tags**:
Each property test references its design document property using the format:
**Feature: yojana-mitra, Property {number}: {property_text}**

### Test Data Generation

**Synthetic Data Generators**:
- Indian names, addresses, and demographic data
- Government scheme database with realistic eligibility criteria  
- Audio samples in supported languages (using AI4Bharat TTS)
- Network condition simulators (2G, 3G, offline)
- User context variations covering rural Indian demographics

**Real Data Integration**:
- Actual government scheme data from official sources
- Regional language samples from native speakers
- Performance benchmarks from target device specifications
- Accessibility testing with assistive technologies

### Performance Testing

**Load Testing**:
- Concurrent user simulation (up to 1000 users)
- Network bandwidth throttling (2G conditions)
- Memory usage monitoring on low-end devices
- Cache performance under various storage constraints

**Accessibility Testing**:
- Screen reader compatibility
- High contrast mode validation
- Large text scaling verification
- Voice-only navigation testing

### Integration Testing

**AWS Service Integration**:
- Amazon Transcribe accuracy testing with Indian accents
- Bedrock prompt optimization and response validation
- Polly voice quality assessment for Indian languages
- DynamoDB performance under various load conditions
- Lambda cold start optimization and monitoring

**Fallback Service Testing**:
- Web Speech API cross-browser compatibility
- Google AI Studio rate limiting and error handling
- Hugging Face Inference API reliability testing
- IndexedDB performance on low-end devices
- Service switching logic validation

**Cost Monitoring and Free Tier Testing**:
- AWS usage tracking and alert configuration
- Automatic fallback when approaching limits
- Cost optimization strategies validation
- Free tier exhaustion scenarios

**Cross-Platform Testing**:
- Mobile browser compatibility (Android/iOS)
- Progressive Web App installation and functionality
- Service Worker behavior across different browsers
- Offline/online state transition testing

The testing strategy ensures that Yojana Mitra provides reliable, accessible, and culturally appropriate service to rural Indian populations while maintaining high performance standards under resource constraints.