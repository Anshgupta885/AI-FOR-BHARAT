# AI Career Reality Checker - Design Document

## High-Level Architecture

The AI Career Reality Checker follows a serverless, event-driven architecture on AWS, designed for scalability, cost-efficiency, and minimal operational overhead.

### Architecture Diagram (Conceptual)

```
┌─────────────────────────────────────────────────────────────────┐
│                         Client Layer                             │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Next.js Frontend (React)                                 │  │
│  │  - Static Site Hosting (S3 + CloudFront)                  │  │
│  │  - Client-side State Management (React Context/Zustand)   │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              │ HTTPS
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      API Gateway Layer                           │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  AWS API Gateway (REST API)                               │  │
│  │  - Authentication & Authorization                         │  │
│  │  - Rate Limiting & Throttling                             │  │
│  │  - Request Validation                                     │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Application Layer (Lambda)                    │
│  ┌────────────────┐  ┌────────────────┐  ┌─────────────────┐  │
│  │ User Service   │  │ Career Service │  │ Roadmap Service │  │
│  │ - Auth         │  │ - Analysis     │  │ - Generation    │  │
│  │ - Profile      │  │ - Scoring      │  │ - Tracking      │  │
│  └────────────────┘  └────────────────┘  └─────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
                ┌─────────────┼─────────────┐
                ▼             ▼             ▼
┌──────────────────┐  ┌──────────────┐  ┌──────────────────┐
│   DynamoDB       │  │ Amazon       │  │ External APIs    │
│   - Users        │  │ Bedrock      │  │ - Job Market     │
│   - Careers      │  │ (Claude)     │  │ - Salary Data    │
│   - Roadmaps     │  │              │  │                  │
└──────────────────┘  └──────────────┘  └──────────────────┘
```

### Architecture Principles

1. **Serverless-First**: Eliminate server management, auto-scale, pay-per-use
2. **Event-Driven**: Asynchronous processing for heavy operations
3. **Microservices**: Loosely coupled services with single responsibilities
4. **API-First**: Well-defined contracts between frontend and backend
5. **Security by Design**: Authentication, encryption, and least privilege access

## System Components

### 1. Frontend Layer (Next.js + React)

**Technology Stack**
- Framework: Next.js 14+ (App Router)
- UI Library: React 18+
- Styling: Tailwind CSS
- State Management: Zustand / React Context
- HTTP Client: Axios
- Charts: Recharts / Chart.js
- Forms: React Hook Form + Zod validation

**Key Responsibilities**
- User interface rendering and interaction
- Client-side routing and navigation
- Form validation and submission
- State management
- API communication
- Data visualization

**Hosting**
- Static assets: AWS S3
- CDN: AWS CloudFront
- Domain: Route 53


### 2. API Gateway Layer

**Technology**: AWS API Gateway (REST API)

**Key Responsibilities**
- Request routing to appropriate Lambda functions
- Authentication and authorization (JWT validation)
- Rate limiting and throttling
- Request/response transformation
- CORS configuration
- API versioning

**Configuration**
- Throttling: 1000 requests/second burst, 500 steady state
- Rate Limiting: 100 requests/minute per user
- Timeout: 29 seconds (Lambda max)
- Binary media types: image/*, application/pdf

### 3. Application Layer (AWS Lambda + FastAPI)

**Technology Stack**
- Runtime: Python 3.11+
- Framework: FastAPI
- Lambda Handler: Mangum (ASGI adapter)
- Validation: Pydantic v2
- HTTP Client: httpx (async)

**Service Architecture**

#### 3.1 User Service
**Responsibilities**
- User registration and authentication
- Profile management (CRUD operations)
- Skill and experience tracking
- Progress monitoring

**Key Functions**
- `register_user()`: Create new user account
- `authenticate_user()`: Login and JWT generation
- `get_user_profile()`: Retrieve user data
- `update_user_profile()`: Modify user information
- `track_progress()`: Update learning progress

#### 3.2 Career Analysis Service
**Responsibilities**
- Career goal processing
- Market data aggregation
- Reality Gap Score calculation
- Skill comparison analysis

**Key Functions**
- `analyze_career_goal()`: Process user's career input
- `fetch_market_data()`: Aggregate job market information
- `calculate_reality_score()`: Compute Reality Gap Score
- `compare_skills()`: Match user skills with requirements
- `suggest_alternatives()`: Generate alternative career paths

#### 3.3 Roadmap Generation Service
**Responsibilities**
- AI-powered roadmap creation
- Learning resource curation
- Timeline planning
- Project recommendations

**Key Functions**
- `generate_roadmap()`: Create personalized learning path
- `curate_resources()`: Select relevant learning materials
- `recommend_projects()`: Suggest portfolio projects
- `create_timeline()`: Build week-by-week schedule

#### 3.4 Data Aggregation Service
**Responsibilities**
- External API integration
- Data caching and refresh
- Market trend analysis

**Key Functions**
- `fetch_job_postings()`: Retrieve job listings
- `aggregate_salary_data()`: Compile salary information
- `analyze_skill_trends()`: Identify trending skills
- `cache_market_data()`: Store frequently accessed data

### 4. Data Layer

#### 4.1 Amazon DynamoDB

**Why DynamoDB?**
- Serverless and fully managed
- Automatic scaling
- Single-digit millisecond latency
- Cost-effective for read-heavy workloads
- Native AWS integration

**Table Design** (See Database Schema section for details)

#### 4.2 Amazon S3

**Usage**
- Static website hosting (Next.js build)
- User-generated content (profile pictures, exported PDFs)
- Learning resource metadata
- Backup storage

**Bucket Structure**
```
career-reality-checker/
├── frontend/              # Next.js static files
├── user-uploads/          # User profile pictures
├── exports/               # Generated PDF reports
└── resources/             # Learning resource metadata
```

### 5. AI Layer (Amazon Bedrock)

**Model**: Claude 3 (Anthropic) via Amazon Bedrock

**Usage Scenarios**
1. **Roadmap Generation**: Create personalized learning paths
2. **Career Advice**: Generate contextual recommendations
3. **Skill Gap Analysis**: Provide detailed gap explanations
4. **Alternative Suggestions**: Reason about career alternatives
5. **Resource Summarization**: Curate and describe learning materials

**Integration Pattern**
- Async invocation for long-running tasks
- Streaming responses for real-time feedback
- Prompt templates with variable injection
- Response caching for common queries

### 6. External Integrations

**Job Market Data APIs**
- LinkedIn Jobs API (if available)
- Indeed API
- Naukri.com API (India-specific)
- Custom web scraping (fallback)

**Salary Data Sources**
- Glassdoor API
- AmbitionBox API
- PayScale API
- Government labor statistics

## Detailed Component Design

### Authentication Flow

```
User → Frontend → API Gateway → Lambda (User Service)
                                      ↓
                                 Validate Credentials
                                      ↓
                                 Generate JWT Token
                                      ↓
                                 Return Token + User Data
```

**JWT Token Structure**
```json
{
  "sub": "user_id",
  "email": "user@example.com",
  "exp": 1234567890,
  "iat": 1234567890,
  "role": "user"
}
```

**Token Storage**: HTTP-only cookie + localStorage (for client-side checks)

### Reality Gap Score Calculation Flow

```
User Input → Career Analysis Service
                ↓
          Fetch Market Data
                ↓
          Calculate Components:
          ├── Skill Match (40%)
          ├── Experience Level (30%)
          ├── Time Feasibility (20%)
          └── Salary Realism (10%)
                ↓
          Aggregate Score (0-100)
                ↓
          Store in DynamoDB
                ↓
          Return to Frontend
```

### AI Roadmap Generation Flow

```
User Profile + Career Goal + Reality Score
                ↓
    Roadmap Generation Service
                ↓
    Prepare Prompt with Context
                ↓
    Amazon Bedrock (Claude)
                ↓
    Parse AI Response
                ↓
    Enrich with Resources
                ↓
    Structure Timeline
                ↓
    Store in DynamoDB
                ↓
    Return to Frontend
```

## Data Flow Explanation

### End-to-End User Journey

1. **User Registration**
   - User submits registration form
   - Frontend validates input
   - API Gateway routes to User Service Lambda
   - Lambda creates user in DynamoDB
   - Verification email sent (via SES)
   - JWT token generated and returned

2. **Profile Creation**
   - User fills profile form (skills, experience, education)
   - Frontend sends profile data
   - User Service Lambda validates and stores in DynamoDB
   - Profile completion percentage calculated

3. **Career Goal Analysis**
   - User inputs desired role, salary, timeline
   - Career Analysis Service triggered
   - Service fetches market data from external APIs
   - Data cached in DynamoDB for 7 days
   - Reality Gap Score calculated
   - Results stored and returned

4. **Roadmap Generation**
   - User requests personalized roadmap
   - Roadmap Service gathers user profile + career analysis
   - Prompt constructed with context
   - Amazon Bedrock invoked with prompt
   - AI response parsed and structured
   - Learning resources matched from database
   - Timeline created based on user availability
   - Roadmap stored in DynamoDB
   - Frontend displays interactive roadmap

5. **Progress Tracking**
   - User marks milestones as complete
   - Frontend updates progress state
   - User Service Lambda updates DynamoDB
   - Reality Gap Score recalculated
   - Dashboard refreshed with new metrics

## Database Schema

### DynamoDB Table Design

#### Table 1: Users

**Primary Key**: `user_id` (String, Partition Key)

**Attributes**:
```json
{
  "user_id": "uuid",
  "email": "string",
  "password_hash": "string",
  "full_name": "string",
  "created_at": "timestamp",
  "updated_at": "timestamp",
  "email_verified": "boolean",
  "profile": {
    "education": {
      "degree": "string",
      "institution": "string",
      "tier": "string",
      "graduation_year": "number"
    },
    "experience": {
      "current_role": "string",
      "years": "number",
      "company": "string"
    },
    "skills": [
      {
        "name": "string",
        "proficiency": "string",
        "years": "number"
      }
    ],
    "projects": [
      {
        "title": "string",
        "description": "string",
        "tech_stack": ["string"],
        "url": "string"
      }
    ],
    "certifications": ["string"],
    "availability_hours_per_week": "number"
  }
}
```

**GSI 1**: `email` (Partition Key) - For login lookups

#### Table 2: CareerAnalyses

**Primary Key**: `analysis_id` (String, Partition Key)
**Sort Key**: `user_id` (String)

**Attributes**:
```json
{
  "analysis_id": "uuid",
  "user_id": "string",
  "created_at": "timestamp",
  "career_goal": {
    "role": "string",
    "expected_salary": "number",
    "timeline_months": "number",
    "work_mode": "string",
    "target_companies": ["string"]
  },
  "market_data": {
    "required_skills": [
      {
        "skill": "string",
        "importance": "number",
        "proficiency_required": "string"
      }
    ],
    "typical_experience_years": "number",
    "salary_range": {
      "min": "number",
      "max": "number",
      "median": "number"
    },
    "job_postings_count": "number",
    "competition_level": "string",
    "demand_trend": "string"
  },
  "reality_gap_score": {
    "total_score": "number",
    "components": {
      "skill_match": {
        "score": "number",
        "weight": 0.4,
        "details": {
          "matching_skills": ["string"],
          "missing_skills": ["string"],
          "partial_skills": ["string"]
        }
      },
      "experience_level": {
        "score": "number",
        "weight": 0.3,
        "details": {
          "user_years": "number",
          "required_years": "number",
          "gap": "number"
        }
      },
      "time_feasibility": {
        "score": "number",
        "weight": 0.2,
        "details": {
          "user_timeline": "number",
          "realistic_timeline": "number",
          "feasibility": "string"
        }
      },
      "salary_realism": {
        "score": "number",
        "weight": 0.1,
        "details": {
          "expected": "number",
          "market_median": "number",
          "alignment": "string"
        }
      }
    }
  },
  "alternative_careers": [
    {
      "role": "string",
      "reality_score": "number",
      "reason": "string",
      "matching_skills": ["string"]
    }
  ]
}
```

**GSI 1**: `user_id` (Partition Key), `created_at` (Sort Key) - For user's analysis history

#### Table 3: Roadmaps

**Primary Key**: `roadmap_id` (String, Partition Key)
**Sort Key**: `user_id` (String)

**Attributes**:
```json
{
  "roadmap_id": "uuid",
  "user_id": "string",
  "analysis_id": "string",
  "created_at": "timestamp",
  "updated_at": "timestamp",
  "target_role": "string",
  "total_duration_weeks": "number",
  "learning_path": [
    {
      "phase": "number",
      "phase_name": "string",
      "duration_weeks": "number",
      "skills_to_learn": [
        {
          "skill": "string",
          "estimated_hours": "number",
          "priority": "string",
          "resources": [
            {
              "title": "string",
              "type": "string",
              "url": "string",
              "duration": "string",
              "difficulty": "string"
            }
          ]
        }
      ]
    }
  ],
  "project_recommendations": [
    {
      "title": "string",
      "description": "string",
      "tech_stack": ["string"],
      "difficulty": "string",
      "estimated_hours": "number",
      "learning_outcomes": ["string"]
    }
  ],
  "milestones": [
    {
      "week": "number",
      "title": "string",
      "description": "string",
      "completed": "boolean",
      "completed_at": "timestamp"
    }
  ],
  "progress": {
    "completed_weeks": "number",
    "skills_acquired": ["string"],
    "projects_completed": ["string"],
    "current_reality_score": "number"
  }
}
```

**GSI 1**: `user_id` (Partition Key), `created_at` (Sort Key) - For user's roadmaps

#### Table 4: MarketDataCache

**Primary Key**: `role` (String, Partition Key)
**TTL Attribute**: `expires_at` (Number)

**Attributes**:
```json
{
  "role": "string",
  "cached_at": "timestamp",
  "expires_at": "timestamp",
  "data": {
    "job_postings": ["object"],
    "salary_data": "object",
    "skill_requirements": ["object"],
    "market_trends": "object"
  }
}
```

**Purpose**: Cache market data for 7 days to reduce external API calls

#### Table 5: LearningResources

**Primary Key**: `resource_id` (String, Partition Key)

**Attributes**:
```json
{
  "resource_id": "uuid",
  "title": "string",
  "type": "string",
  "url": "string",
  "skills": ["string"],
  "difficulty": "string",
  "duration": "string",
  "rating": "number",
  "description": "string",
  "is_free": "boolean",
  "platform": "string",
  "created_at": "timestamp"
}
```

**GSI 1**: `skills` (Partition Key), `rating` (Sort Key) - For skill-based resource lookup


## API Endpoints

### Base URL
```
Production: https://api.careerreality.com/v1
Development: https://dev-api.careerreality.com/v1
```

### Authentication Endpoints

#### POST /auth/register
**Description**: Register a new user

**Request Body**:
```json
{
  "email": "user@example.com",
  "password": "SecurePass123!",
  "full_name": "John Doe"
}
```

**Response** (201 Created):
```json
{
  "success": true,
  "data": {
    "user_id": "uuid",
    "email": "user@example.com",
    "full_name": "John Doe",
    "token": "jwt_token_here"
  },
  "message": "Registration successful. Please verify your email."
}
```

#### POST /auth/login
**Description**: Authenticate user and get JWT token

**Request Body**:
```json
{
  "email": "user@example.com",
  "password": "SecurePass123!"
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "user_id": "uuid",
    "email": "user@example.com",
    "full_name": "John Doe",
    "token": "jwt_token_here",
    "profile_complete": false
  }
}
```

#### POST /auth/refresh
**Description**: Refresh JWT token

**Headers**: `Authorization: Bearer <token>`

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "token": "new_jwt_token_here"
  }
}
```

### User Profile Endpoints

#### GET /users/profile
**Description**: Get current user's profile

**Headers**: `Authorization: Bearer <token>`

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "user_id": "uuid",
    "email": "user@example.com",
    "full_name": "John Doe",
    "profile": {
      "education": {
        "degree": "B.Tech Computer Science",
        "institution": "ABC College",
        "tier": "Tier-3",
        "graduation_year": 2024
      },
      "experience": {
        "current_role": "Junior Developer",
        "years": 1.5,
        "company": "XYZ Tech"
      },
      "skills": [
        {
          "name": "Python",
          "proficiency": "Intermediate",
          "years": 2
        },
        {
          "name": "React",
          "proficiency": "Beginner",
          "years": 0.5
        }
      ],
      "projects": [],
      "certifications": [],
      "availability_hours_per_week": 20
    },
    "profile_completion": 65
  }
}
```

#### PUT /users/profile
**Description**: Update user profile

**Headers**: `Authorization: Bearer <token>`

**Request Body**:
```json
{
  "profile": {
    "education": {
      "degree": "B.Tech Computer Science",
      "institution": "ABC College",
      "tier": "Tier-3",
      "graduation_year": 2024
    },
    "skills": [
      {
        "name": "Python",
        "proficiency": "Intermediate",
        "years": 2
      }
    ],
    "availability_hours_per_week": 20
  }
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "profile_completion": 75,
    "updated_at": "2026-02-14T10:30:00Z"
  },
  "message": "Profile updated successfully"
}
```

### Career Analysis Endpoints

#### POST /career/analyze
**Description**: Analyze career goal and calculate Reality Gap Score

**Headers**: `Authorization: Bearer <token>`

**Request Body**:
```json
{
  "career_goal": {
    "role": "Senior Software Engineer",
    "expected_salary": 2000000,
    "timeline_months": 12,
    "work_mode": "hybrid",
    "target_companies": ["Google", "Microsoft", "Amazon"]
  }
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "analysis_id": "uuid",
    "reality_gap_score": {
      "total_score": 58,
      "interpretation": "Moderate Reality Gap",
      "components": {
        "skill_match": {
          "score": 65,
          "weight": 0.4,
          "weighted_score": 26,
          "details": {
            "matching_skills": ["Python", "Git"],
            "missing_skills": ["System Design", "Kubernetes", "AWS"],
            "partial_skills": ["React"]
          }
        },
        "experience_level": {
          "score": 50,
          "weight": 0.3,
          "weighted_score": 15,
          "details": {
            "user_years": 1.5,
            "required_years": 5,
            "gap": 3.5
          }
        },
        "time_feasibility": {
          "score": 45,
          "weight": 0.2,
          "weighted_score": 9,
          "details": {
            "user_timeline": 12,
            "realistic_timeline": 24,
            "feasibility": "Challenging but possible with intensive effort"
          }
        },
        "salary_realism": {
          "score": 80,
          "weight": 0.1,
          "weighted_score": 8,
          "details": {
            "expected": 2000000,
            "market_median": 1800000,
            "alignment": "Slightly optimistic but achievable"
          }
        }
      }
    },
    "market_data": {
      "required_skills": [
        {
          "skill": "System Design",
          "importance": 95,
          "proficiency_required": "Advanced"
        },
        {
          "skill": "Python/Java",
          "importance": 90,
          "proficiency_required": "Advanced"
        },
        {
          "skill": "AWS/Cloud",
          "importance": 85,
          "proficiency_required": "Intermediate"
        }
      ],
      "typical_experience_years": 5,
      "salary_range": {
        "min": 1500000,
        "max": 2500000,
        "median": 1800000
      },
      "job_postings_count": 1247,
      "competition_level": "High",
      "demand_trend": "Growing"
    },
    "alternative_careers": [
      {
        "role": "Software Engineer (Mid-Level)",
        "reality_score": 78,
        "reason": "Better aligned with current experience level",
        "matching_skills": ["Python", "React", "Git"]
      },
      {
        "role": "Full Stack Developer",
        "reality_score": 72,
        "reason": "Leverages existing skills, shorter timeline",
        "matching_skills": ["Python", "React"]
      }
    ]
  }
}
```

#### GET /career/analyses
**Description**: Get user's career analysis history

**Headers**: `Authorization: Bearer <token>`

**Query Parameters**:
- `limit` (optional): Number of results (default: 10)
- `offset` (optional): Pagination offset (default: 0)

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "analyses": [
      {
        "analysis_id": "uuid",
        "target_role": "Senior Software Engineer",
        "reality_score": 58,
        "created_at": "2026-02-14T10:00:00Z"
      }
    ],
    "total": 1,
    "limit": 10,
    "offset": 0
  }
}
```

#### GET /career/analyses/:analysis_id
**Description**: Get specific career analysis details

**Headers**: `Authorization: Bearer <token>`

**Response** (200 OK): Same as POST /career/analyze response

### Roadmap Endpoints

#### POST /roadmap/generate
**Description**: Generate personalized learning roadmap

**Headers**: `Authorization: Bearer <token>`

**Request Body**:
```json
{
  "analysis_id": "uuid"
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "roadmap_id": "uuid",
    "target_role": "Senior Software Engineer",
    "total_duration_weeks": 52,
    "learning_path": [
      {
        "phase": 1,
        "phase_name": "Foundation Strengthening",
        "duration_weeks": 12,
        "skills_to_learn": [
          {
            "skill": "Data Structures & Algorithms",
            "estimated_hours": 80,
            "priority": "High",
            "resources": [
              {
                "title": "LeetCode Patterns",
                "type": "Practice Platform",
                "url": "https://leetcode.com",
                "duration": "3 months",
                "difficulty": "Medium"
              },
              {
                "title": "Grokking Algorithms",
                "type": "Book",
                "url": "https://example.com",
                "duration": "40 hours",
                "difficulty": "Beginner"
              }
            ]
          }
        ]
      },
      {
        "phase": 2,
        "phase_name": "System Design Mastery",
        "duration_weeks": 16,
        "skills_to_learn": [
          {
            "skill": "System Design",
            "estimated_hours": 120,
            "priority": "Critical",
            "resources": [
              {
                "title": "System Design Primer",
                "type": "GitHub Repository",
                "url": "https://github.com/donnemartin/system-design-primer",
                "duration": "60 hours",
                "difficulty": "Advanced"
              }
            ]
          }
        ]
      }
    ],
    "project_recommendations": [
      {
        "title": "Distributed Task Queue System",
        "description": "Build a scalable task queue with Redis and Python",
        "tech_stack": ["Python", "Redis", "Docker", "AWS"],
        "difficulty": "Advanced",
        "estimated_hours": 60,
        "learning_outcomes": [
          "Distributed systems concepts",
          "Message queuing",
          "Scalability patterns"
        ]
      }
    ],
    "milestones": [
      {
        "week": 4,
        "title": "Complete DSA Fundamentals",
        "description": "Solve 50 LeetCode problems across all patterns",
        "completed": false
      },
      {
        "week": 12,
        "title": "Build First Portfolio Project",
        "description": "Complete the REST API project",
        "completed": false
      }
    ]
  }
}
```

#### GET /roadmap/:roadmap_id
**Description**: Get roadmap details

**Headers**: `Authorization: Bearer <token>`

**Response** (200 OK): Same as POST /roadmap/generate response

#### PUT /roadmap/:roadmap_id/progress
**Description**: Update roadmap progress

**Headers**: `Authorization: Bearer <token>`

**Request Body**:
```json
{
  "milestone_week": 4,
  "completed": true,
  "skills_acquired": ["Data Structures"],
  "projects_completed": []
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "progress": {
      "completed_weeks": 4,
      "skills_acquired": ["Data Structures"],
      "projects_completed": [],
      "current_reality_score": 62
    },
    "updated_at": "2026-02-14T10:30:00Z"
  },
  "message": "Progress updated successfully"
}
```

#### GET /roadmap/user/active
**Description**: Get user's active roadmaps

**Headers**: `Authorization: Bearer <token>`

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "roadmaps": [
      {
        "roadmap_id": "uuid",
        "target_role": "Senior Software Engineer",
        "progress_percentage": 15,
        "created_at": "2026-02-01T10:00:00Z"
      }
    ]
  }
}
```

### Dashboard Endpoints

#### GET /dashboard/stats
**Description**: Get user dashboard statistics

**Headers**: `Authorization: Bearer <token>`

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "current_reality_score": 62,
    "score_improvement": 4,
    "active_roadmaps": 1,
    "completed_milestones": 2,
    "total_milestones": 13,
    "skills_acquired": 3,
    "learning_streak_days": 12,
    "total_learning_hours": 48,
    "next_milestone": {
      "week": 8,
      "title": "Complete System Design Basics",
      "due_date": "2026-03-15"
    }
  }
}
```

### Resource Endpoints

#### GET /resources/search
**Description**: Search learning resources

**Query Parameters**:
- `skill` (required): Skill name
- `difficulty` (optional): beginner/intermediate/advanced
- `type` (optional): course/book/video/practice
- `free_only` (optional): true/false

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "resources": [
      {
        "resource_id": "uuid",
        "title": "Python for Everybody",
        "type": "course",
        "url": "https://example.com",
        "difficulty": "beginner",
        "duration": "40 hours",
        "rating": 4.8,
        "is_free": true,
        "platform": "Coursera"
      }
    ],
    "total": 15
  }
}
```

## Reality Gap Scoring Algorithm

### Algorithm Overview

The Reality Gap Score is a weighted composite score (0-100) that quantifies the gap between a user's career expectations and market realities.

### Component Breakdown

#### 1. Skill Match Score (40% weight)

**Formula**:
```
Skill Match Score = (Matching Skills Weight + Partial Skills Weight × 0.5) / Total Required Skills Weight × 100
```

**Calculation Steps**:
1. Extract required skills from market data with importance weights
2. Compare with user's skills and proficiency levels
3. Categorize as:
   - **Matching**: User has skill at required proficiency or higher
   - **Partial**: User has skill but below required proficiency
   - **Missing**: User doesn't have the skill
4. Calculate weighted score

**Example**:
```
Required Skills:
- Python (importance: 90, required: Advanced)
- System Design (importance: 95, required: Advanced)
- AWS (importance: 85, required: Intermediate)
- Docker (importance: 70, required: Intermediate)

User Skills:
- Python (proficiency: Intermediate) → Partial match
- AWS (proficiency: Beginner) → Partial match

Calculation:
Total weight = 90 + 95 + 85 + 70 = 340
Matching weight = 0
Partial weight = 90 + 85 = 175
Score = (0 + 175 × 0.5) / 340 × 100 = 25.7
```

#### 2. Experience Level Score (30% weight)

**Formula**:
```
Experience Score = max(0, 100 - (|Required Years - User Years| / Required Years × 100))
```

**Calculation Steps**:
1. Determine typical experience requirement from market data
2. Compare with user's years of experience
3. Calculate percentage gap
4. Apply penalty for both under and over-qualification

**Example**:
```
Required: 5 years
User: 1.5 years
Gap: 3.5 years

Score = max(0, 100 - (3.5 / 5 × 100))
      = max(0, 100 - 70)
      = 30
```

#### 3. Time Feasibility Score (20% weight)

**Formula**:
```
Time Score = min(100, (User Timeline / Realistic Timeline) × 100)
```

**Realistic Timeline Calculation**:
```
Realistic Timeline = (Missing Skills Hours + Project Hours + Buffer) / (User Hours Per Week)
```

**Calculation Steps**:
1. Calculate total hours needed for missing skills
2. Add project building time
3. Add 30% buffer for practice and revision
4. Divide by user's available hours per week
5. Compare with user's expected timeline

**Example**:
```
Missing skills: 200 hours
Projects: 100 hours
Buffer (30%): 90 hours
Total: 390 hours

User availability: 20 hours/week
Realistic timeline: 390 / 20 = 19.5 weeks ≈ 5 months

User timeline: 12 months
Score = min(100, (12 / 5) × 100) = 100 (capped)

If user timeline was 3 months:
Score = min(100, (3 / 5) × 100) = 60
```

#### 4. Salary Realism Score (10% weight)

**Formula**:
```
Salary Score = max(0, 100 - |Expected - Median| / Median × 100)
```

**Calculation Steps**:
1. Get market salary range for role and experience level
2. Calculate median salary
3. Compare with user's expectation
4. Apply penalty for deviation

**Example**:
```
Market median: ₹18,00,000
User expectation: ₹20,00,000
Difference: ₹2,00,000

Score = max(0, 100 - (200000 / 1800000 × 100))
      = max(0, 100 - 11.1)
      = 88.9
```

### Final Score Calculation

```
Reality Gap Score = (Skill Match × 0.4) + (Experience × 0.3) + (Time × 0.2) + (Salary × 0.1)
```

**Example**:
```
Skill Match: 25.7 × 0.4 = 10.28
Experience: 30 × 0.3 = 9.0
Time: 100 × 0.2 = 20.0
Salary: 88.9 × 0.1 = 8.89

Total = 10.28 + 9.0 + 20.0 + 8.89 = 48.17 ≈ 48
```

### Score Interpretation

- **0-30**: High Reality Gap - Significant adjustments needed
- **31-60**: Moderate Reality Gap - Achievable with focused effort
- **61-85**: Low Reality Gap - Well-aligned expectations
- **86-100**: Excellent Alignment - Ready to pursue


## AI Prompt Design Strategy

### Prompt Engineering Principles

1. **Context-Rich Prompts**: Include comprehensive user profile and market data
2. **Structured Output**: Request JSON-formatted responses for easy parsing
3. **Constraint-Based**: Set clear boundaries (timeline, budget, free resources)
4. **Iterative Refinement**: Use multi-turn conversations for complex roadmaps
5. **Validation**: Include verification steps in prompts

### Roadmap Generation Prompt Template

```
You are an expert career advisor specializing in technology careers. Generate a personalized learning roadmap based on the following information:

USER PROFILE:
- Current Role: {current_role}
- Experience: {years} years
- Current Skills: {skills_list}
- Education: {education}
- Available Time: {hours_per_week} hours/week

CAREER GOAL:
- Target Role: {target_role}
- Timeline: {timeline_months} months
- Expected Salary: ₹{expected_salary}

REALITY GAP ANALYSIS:
- Overall Score: {reality_score}/100
- Missing Skills: {missing_skills}
- Experience Gap: {experience_gap} years
- Realistic Timeline: {realistic_timeline} months

REQUIREMENTS:
1. Create a phase-by-phase learning path (3-5 phases)
2. For each skill, estimate learning hours
3. Recommend ONLY free learning resources
4. Suggest 3-5 portfolio projects
5. Set weekly milestones
6. Prioritize skills by importance and user's current level
7. Account for user's available time per week

OUTPUT FORMAT (JSON):
{
  "learning_path": [
    {
      "phase": 1,
      "phase_name": "string",
      "duration_weeks": number,
      "focus_areas": ["string"],
      "skills": [
        {
          "skill_name": "string",
          "estimated_hours": number,
          "priority": "High|Medium|Low",
          "learning_approach": "string"
        }
      ]
    }
  ],
  "projects": [
    {
      "title": "string",
      "description": "string",
      "tech_stack": ["string"],
      "estimated_hours": number,
      "difficulty": "Beginner|Intermediate|Advanced",
      "learning_outcomes": ["string"]
    }
  ],
  "weekly_milestones": [
    {
      "week": number,
      "milestone": "string",
      "deliverables": ["string"]
    }
  ],
  "additional_advice": "string"
}

Generate the roadmap now.
```

### Alternative Career Suggestion Prompt Template

```
Analyze the following career goal and suggest 3-5 alternative career paths that would be a better fit:

USER PROFILE:
- Current Skills: {skills_list}
- Experience: {years} years
- Education: {education}

ORIGINAL GOAL:
- Target Role: {target_role}
- Reality Gap Score: {reality_score}/100 (Low score indicates poor fit)

ANALYSIS:
- Matching Skills: {matching_skills}
- Missing Skills: {missing_skills}
- Key Strengths: {strengths}

REQUIREMENTS:
1. Suggest roles that leverage user's existing skills
2. Provide realistic alternatives with higher Reality Gap Scores
3. Explain why each alternative is a better fit
4. Include transition difficulty and timeline
5. Mention salary expectations for each alternative

OUTPUT FORMAT (JSON):
{
  "alternatives": [
    {
      "role": "string",
      "estimated_reality_score": number,
      "why_better_fit": "string",
      "leveraged_skills": ["string"],
      "skills_to_learn": ["string"],
      "transition_timeline": "string",
      "salary_range": "string",
      "difficulty": "Easy|Moderate|Challenging"
    }
  ]
}

Generate alternatives now.
```

### Skill Gap Explanation Prompt Template

```
Explain the skill gap for a user transitioning to a new role:

USER SKILLS:
{user_skills_with_proficiency}

REQUIRED SKILLS FOR {target_role}:
{required_skills_with_importance}

Provide:
1. Detailed explanation of each missing skill and why it's important
2. How user's existing skills can help learn missing skills
3. Realistic time estimates for acquiring each skill
4. Learning path dependencies (which skills to learn first)
5. Practical tips for efficient learning

Keep explanations clear, encouraging, and actionable. Format as JSON.
```

### Prompt Optimization Techniques

1. **Few-Shot Learning**: Include 1-2 examples of ideal outputs
2. **Temperature Control**: Use 0.7 for creative roadmaps, 0.3 for factual analysis
3. **Token Management**: Limit context to 4000 tokens, output to 2000 tokens
4. **Caching**: Cache common prompt templates and user profiles
5. **Fallback Handling**: Provide default structure if AI response is malformed

## Folder Structure

### Backend (FastAPI + Lambda)

```
backend/
├── src/
│   ├── api/
│   │   ├── __init__.py
│   │   ├── dependencies.py          # Shared dependencies (auth, db)
│   │   └── routes/
│   │       ├── __init__.py
│   │       ├── auth.py              # Authentication endpoints
│   │       ├── users.py             # User profile endpoints
│   │       ├── career.py            # Career analysis endpoints
│   │       ├── roadmap.py           # Roadmap endpoints
│   │       ├── dashboard.py         # Dashboard endpoints
│   │       └── resources.py         # Learning resources endpoints
│   ├── core/
│   │   ├── __init__.py
│   │   ├── config.py                # Configuration management
│   │   ├── security.py              # JWT, password hashing
│   │   └── logging.py               # Logging configuration
│   ├── models/
│   │   ├── __init__.py
│   │   ├── user.py                  # User Pydantic models
│   │   ├── career.py                # Career analysis models
│   │   ├── roadmap.py               # Roadmap models
│   │   └── common.py                # Shared models
│   ├── services/
│   │   ├── __init__.py
│   │   ├── auth_service.py          # Authentication logic
│   │   ├── user_service.py          # User management logic
│   │   ├── career_service.py        # Career analysis logic
│   │   ├── roadmap_service.py       # Roadmap generation logic
│   │   ├── market_data_service.py   # External API integration
│   │   ├── ai_service.py            # Amazon Bedrock integration
│   │   └── scoring_service.py       # Reality Gap Score calculation
│   ├── repositories/
│   │   ├── __init__.py
│   │   ├── user_repository.py       # User data access
│   │   ├── career_repository.py     # Career data access
│   │   ├── roadmap_repository.py    # Roadmap data access
│   │   └── resource_repository.py   # Resource data access
│   ├── utils/
│   │   ├── __init__.py
│   │   ├── validators.py            # Input validation helpers
│   │   ├── formatters.py            # Data formatting utilities
│   │   └── constants.py             # Application constants
│   └── main.py                      # FastAPI application entry
├── tests/
│   ├── __init__.py
│   ├── test_auth.py
│   ├── test_career.py
│   ├── test_roadmap.py
│   └── test_scoring.py
├── lambda_handler.py                # AWS Lambda entry point
├── requirements.txt                 # Python dependencies
├── requirements-dev.txt             # Development dependencies
└── README.md

```

### Frontend (Next.js + React)

```
frontend/
├── public/
│   ├── images/
│   ├── icons/
│   └── favicon.ico
├── src/
│   ├── app/
│   │   ├── layout.tsx               # Root layout
│   │   ├── page.tsx                 # Home page
│   │   ├── (auth)/
│   │   │   ├── login/
│   │   │   │   └── page.tsx
│   │   │   ├── register/
│   │   │   │   └── page.tsx
│   │   │   └── layout.tsx
│   │   ├── dashboard/
│   │   │   ├── page.tsx             # Dashboard home
│   │   │   └── layout.tsx
│   │   ├── profile/
│   │   │   ├── page.tsx             # Profile management
│   │   │   └── edit/
│   │   │       └── page.tsx
│   │   ├── career-analysis/
│   │   │   ├── page.tsx             # Career goal input
│   │   │   ├── results/
│   │   │   │   └── [id]/
│   │   │   │       └── page.tsx     # Analysis results
│   │   │   └── history/
│   │   │       └── page.tsx
│   │   ├── roadmap/
│   │   │   ├── [id]/
│   │   │   │   └── page.tsx         # Roadmap view
│   │   │   └── active/
│   │   │       └── page.tsx
│   │   └── resources/
│   │       └── page.tsx             # Learning resources
│   ├── components/
│   │   ├── ui/                      # Reusable UI components
│   │   │   ├── Button.tsx
│   │   │   ├── Input.tsx
│   │   │   ├── Card.tsx
│   │   │   ├── Modal.tsx
│   │   │   └── ...
│   │   ├── layout/
│   │   │   ├── Header.tsx
│   │   │   ├── Sidebar.tsx
│   │   │   ├── Footer.tsx
│   │   │   └── Navigation.tsx
│   │   ├── auth/
│   │   │   ├── LoginForm.tsx
│   │   │   ├── RegisterForm.tsx
│   │   │   └── ProtectedRoute.tsx
│   │   ├── career/
│   │   │   ├── CareerGoalForm.tsx
│   │   │   ├── RealityScoreCard.tsx
│   │   │   ├── SkillComparison.tsx
│   │   │   ├── AlternativeCareers.tsx
│   │   │   └── MarketDataDisplay.tsx
│   │   ├── roadmap/
│   │   │   ├── RoadmapTimeline.tsx
│   │   │   ├── LearningPhase.tsx
│   │   │   ├── ProjectCard.tsx
│   │   │   ├── MilestoneTracker.tsx
│   │   │   └── ProgressChart.tsx
│   │   ├── dashboard/
│   │   │   ├── StatsCard.tsx
│   │   │   ├── RecentActivity.tsx
│   │   │   └── NextMilestone.tsx
│   │   └── profile/
│   │       ├── ProfileForm.tsx
│   │       ├── SkillsManager.tsx
│   │       └── ExperienceForm.tsx
│   ├── lib/
│   │   ├── api/
│   │   │   ├── client.ts            # Axios instance
│   │   │   ├── auth.ts              # Auth API calls
│   │   │   ├── career.ts            # Career API calls
│   │   │   ├── roadmap.ts           # Roadmap API calls
│   │   │   └── users.ts             # User API calls
│   │   ├── hooks/
│   │   │   ├── useAuth.ts
│   │   │   ├── useCareerAnalysis.ts
│   │   │   ├── useRoadmap.ts
│   │   │   └── useUser.ts
│   │   ├── store/
│   │   │   ├── authStore.ts         # Auth state (Zustand)
│   │   │   ├── userStore.ts         # User state
│   │   │   └── careerStore.ts       # Career state
│   │   ├── utils/
│   │   │   ├── validators.ts
│   │   │   ├── formatters.ts
│   │   │   └── constants.ts
│   │   └── types/
│   │       ├── user.ts
│   │       ├── career.ts
│   │       ├── roadmap.ts
│   │       └── api.ts
│   └── styles/
│       └── globals.css              # Global styles (Tailwind)
├── .env.local                       # Environment variables
├── .env.example
├── next.config.js
├── tailwind.config.js
├── tsconfig.json
├── package.json
└── README.md
```

### Infrastructure (AWS CDK/Terraform)

```
infrastructure/
├── cdk/                             # AWS CDK (TypeScript)
│   ├── bin/
│   │   └── app.ts                   # CDK app entry
│   ├── lib/
│   │   ├── api-stack.ts             # API Gateway + Lambda
│   │   ├── database-stack.ts        # DynamoDB tables
│   │   ├── frontend-stack.ts        # S3 + CloudFront
│   │   ├── ai-stack.ts              # Bedrock configuration
│   │   └── monitoring-stack.ts      # CloudWatch
│   ├── cdk.json
│   ├── package.json
│   └── tsconfig.json
└── terraform/                       # Alternative: Terraform
    ├── main.tf
    ├── variables.tf
    ├── outputs.tf
    ├── api-gateway.tf
    ├── lambda.tf
    ├── dynamodb.tf
    ├── s3-cloudfront.tf
    └── iam.tf
```

### Project Root

```
ai-career-reality-checker/
├── backend/                         # Backend service
├── frontend/                        # Frontend application
├── infrastructure/                  # IaC files
├── docs/                            # Documentation
│   ├── requirements.md
│   ├── design.md
│   ├── api-documentation.md
│   └── deployment-guide.md
├── scripts/                         # Utility scripts
│   ├── deploy.sh
│   ├── seed-data.py
│   └── test-api.sh
├── .github/
│   └── workflows/
│       ├── backend-ci.yml
│       ├── frontend-ci.yml
│       └── deploy.yml
├── .gitignore
├── README.md
└── LICENSE
```

## Deployment Architecture (AWS)

### Production Environment

```
┌─────────────────────────────────────────────────────────────────┐
│                         Route 53                                 │
│                  (DNS: careerreality.com)                        │
└─────────────────────────────────────────────────────────────────┘
                              │
                ┌─────────────┴─────────────┐
                ▼                           ▼
┌──────────────────────────┐   ┌──────────────────────────┐
│   CloudFront (CDN)       │   │   CloudFront (CDN)       │
│   - Frontend Assets      │   │   - API Caching          │
│   - SSL/TLS (ACM)        │   │   - DDoS Protection      │
└──────────────────────────┘   └──────────────────────────┘
                │                           │
                ▼                           ▼
┌──────────────────────────┐   ┌──────────────────────────┐
│   S3 Bucket              │   │   API Gateway            │
│   - Static Website       │   │   - REST API             │
│   - Versioning Enabled   │   │   - WAF Enabled          │
└──────────────────────────┘   └──────────────────────────┘
                                            │
                        ┌───────────────────┼───────────────────┐
                        ▼                   ▼                   ▼
            ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐
            │ Lambda Function  │ │ Lambda Function  │ │ Lambda Function  │
            │ (User Service)   │ │ (Career Service) │ │ (Roadmap Service)│
            └──────────────────┘ └──────────────────┘ └──────────────────┘
                        │                   │                   │
                        └───────────────────┼───────────────────┘
                                            ▼
                        ┌───────────────────────────────────────┐
                        │         DynamoDB Tables               │
                        │  - Users                              │
                        │  - CareerAnalyses                     │
                        │  - Roadmaps                           │
                        │  - MarketDataCache                    │
                        │  - LearningResources                  │
                        └───────────────────────────────────────┘
                                            │
                        ┌───────────────────┼───────────────────┐
                        ▼                   ▼                   ▼
            ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐
            │ Amazon Bedrock   │ │ CloudWatch       │ │ S3 (Backups)     │
            │ (Claude AI)      │ │ (Logs/Metrics)   │ │ (DynamoDB)       │
            └──────────────────┘ └──────────────────┘ └──────────────────┘
```

### Deployment Pipeline

```
Developer → GitHub → GitHub Actions → AWS
                          │
                          ├─→ Build Backend (Python)
                          │   ├─→ Run Tests
                          │   ├─→ Package Lambda
                          │   └─→ Deploy to Lambda
                          │
                          ├─→ Build Frontend (Next.js)
                          │   ├─→ Run Tests
                          │   ├─→ Build Static Site
                          │   └─→ Deploy to S3
                          │
                          └─→ Update Infrastructure (CDK)
                              └─→ Deploy Stack Changes
```

### Environment Configuration

#### Development
- API Gateway: dev-api.careerreality.com
- Frontend: dev.careerreality.com
- DynamoDB: On-demand billing
- Lambda: 512MB memory, 30s timeout
- CloudWatch: Standard logging

#### Production
- API Gateway: api.careerreality.com
- Frontend: careerreality.com
- DynamoDB: Provisioned capacity with auto-scaling
- Lambda: 1024MB memory, 30s timeout
- CloudWatch: Detailed logging + alarms
- Backup: Daily DynamoDB backups


## Security Considerations

### Authentication & Authorization

1. **JWT Token Security**
   - Tokens signed with RS256 algorithm
   - Short expiration time (24 hours)
   - Refresh token rotation
   - Token blacklisting for logout
   - Secure HTTP-only cookies for token storage

2. **Password Security**
   - Bcrypt hashing (cost factor 12)
   - Minimum password requirements:
     - 8+ characters
     - Mix of uppercase, lowercase, numbers, special chars
   - Password reset with time-limited tokens
   - Account lockout after 5 failed attempts

3. **API Security**
   - Rate limiting per user and IP
   - Request size limits (10MB max)
   - Input validation and sanitization
   - SQL injection prevention (using Pydantic)
   - XSS protection (Content Security Policy)

### Data Protection

1. **Encryption**
   - TLS 1.3 for data in transit
   - DynamoDB encryption at rest (AWS KMS)
   - S3 bucket encryption (AES-256)
   - Sensitive fields encrypted in database

2. **Data Privacy**
   - Minimal data collection
   - User consent for data processing
   - Right to data deletion (GDPR compliance)
   - Data anonymization for analytics
   - No third-party data sharing

3. **Access Control**
   - Principle of least privilege
   - IAM roles for AWS services
   - Resource-based policies
   - User can only access own data
   - Admin role for platform management

### Infrastructure Security

1. **Network Security**
   - VPC isolation (if needed in future)
   - Security groups with minimal ports
   - WAF rules for common attacks
   - DDoS protection via CloudFront
   - API Gateway throttling

2. **Lambda Security**
   - Separate IAM roles per function
   - Environment variables encryption
   - No hardcoded secrets
   - Secrets Manager for API keys
   - Function-level permissions

3. **DynamoDB Security**
   - Fine-grained access control
   - Encryption at rest enabled
   - Point-in-time recovery enabled
   - Backup retention (30 days)
   - VPC endpoints (future enhancement)

### Monitoring & Incident Response

1. **Logging**
   - CloudWatch Logs for all services
   - Structured logging (JSON format)
   - Log retention: 30 days
   - Sensitive data redaction
   - Audit trail for critical operations

2. **Monitoring**
   - CloudWatch alarms for:
     - High error rates (>5%)
     - Slow response times (>3s)
     - Failed authentication attempts
     - DynamoDB throttling
     - Lambda errors
   - Real-time dashboards
   - Weekly security reports

3. **Incident Response**
   - Automated alerts to team
   - Incident response playbook
   - Rollback procedures
   - Post-incident analysis
   - Security patch process

### Compliance

1. **Data Protection Regulations**
   - GDPR compliance (for EU users)
   - Indian IT Act compliance
   - Privacy policy and terms of service
   - Cookie consent management
   - Data processing agreements

2. **Security Best Practices**
   - OWASP Top 10 mitigation
   - Regular security audits
   - Dependency vulnerability scanning
   - Penetration testing (before launch)
   - Security training for team

## Scalability Considerations

### Horizontal Scaling

1. **Lambda Auto-Scaling**
   - Concurrent execution limit: 1000 (default)
   - Reserved concurrency for critical functions
   - Provisioned concurrency for low latency
   - Automatic scaling based on demand

2. **DynamoDB Scaling**
   - On-demand mode for unpredictable traffic
   - Auto-scaling for provisioned capacity
   - Global secondary indexes for query patterns
   - DynamoDB Accelerator (DAX) for caching (future)

3. **API Gateway Scaling**
   - Automatic scaling (no configuration needed)
   - Regional endpoints for low latency
   - Edge-optimized for global users
   - Caching at API Gateway level

### Performance Optimization

1. **Caching Strategy**
   - CloudFront CDN for static assets (TTL: 1 year)
   - API Gateway caching for GET requests (TTL: 5 minutes)
   - DynamoDB caching for market data (TTL: 7 days)
   - Client-side caching (localStorage, React Query)

2. **Database Optimization**
   - Efficient key design (partition key distribution)
   - Sparse indexes for optional attributes
   - Batch operations for bulk reads/writes
   - Query result pagination
   - Composite sort keys for complex queries

3. **Lambda Optimization**
   - Function warming to reduce cold starts
   - Optimal memory allocation (1024MB)
   - Connection pooling for external APIs
   - Async processing for heavy operations
   - Code bundling and tree-shaking

### Load Management

1. **Traffic Patterns**
   - Expected peak: 500 concurrent users
   - Average request rate: 100 req/sec
   - Burst capacity: 1000 req/sec
   - Daily active users: 3000

2. **Throttling Strategy**
   - User-level: 100 requests/minute
   - IP-level: 500 requests/minute
   - Burst allowance: 200 requests
   - Graceful degradation for non-critical features

3. **Cost Optimization**
   - Lambda: Right-size memory allocation
   - DynamoDB: On-demand for variable traffic
   - S3: Lifecycle policies for old data
   - CloudWatch: Log retention policies
   - Bedrock: Response caching for common queries

### Future Scaling Considerations

1. **Multi-Region Deployment**
   - DynamoDB Global Tables
   - CloudFront edge locations
   - Route 53 latency-based routing
   - Regional Lambda deployments

2. **Microservices Evolution**
   - Service mesh for inter-service communication
   - Event-driven architecture with EventBridge
   - Separate databases per service
   - API versioning strategy

3. **Data Archival**
   - Move old analyses to S3 Glacier
   - Aggregate historical data
   - Data retention policies
   - Compliance with data regulations

## Technology Justification

### Why Serverless?

1. **Cost Efficiency**
   - Pay only for actual usage
   - No idle server costs
   - Free tier covers initial users
   - Predictable scaling costs

2. **Operational Simplicity**
   - No server management
   - Automatic scaling
   - Built-in high availability
   - Managed security patches

3. **Development Speed**
   - Focus on business logic
   - Rapid prototyping
   - Easy deployment
   - Quick iterations

### Why DynamoDB?

1. **Performance**
   - Single-digit millisecond latency
   - Consistent performance at scale
   - No query optimization needed
   - Automatic partitioning

2. **Scalability**
   - Seamless scaling
   - No capacity planning
   - Handles traffic spikes
   - Global tables for multi-region

3. **Cost**
   - Free tier: 25GB storage
   - On-demand pricing for variable traffic
   - No database administration costs

### Why Amazon Bedrock?

1. **Managed Service**
   - No model hosting required
   - Automatic scaling
   - Multiple model options
   - Built-in security

2. **Cost Predictability**
   - Pay per token
   - No upfront costs
   - Volume discounts
   - Cost controls

3. **Integration**
   - Native AWS integration
   - IAM-based access control
   - CloudWatch monitoring
   - VPC support

### Why Next.js?

1. **Performance**
   - Static site generation
   - Automatic code splitting
   - Image optimization
   - Fast page loads

2. **Developer Experience**
   - File-based routing
   - API routes (if needed)
   - TypeScript support
   - Hot module replacement

3. **SEO**
   - Server-side rendering
   - Meta tag management
   - Sitemap generation
   - Social media previews

### Why FastAPI?

1. **Performance**
   - Async/await support
   - Fast execution (comparable to Node.js)
   - Efficient request handling

2. **Developer Experience**
   - Automatic API documentation
   - Type hints and validation
   - Easy testing
   - Modern Python features

3. **Integration**
   - Pydantic for data validation
   - Easy AWS Lambda integration
   - OpenAPI standard
   - Extensive ecosystem

## Development Workflow

### Local Development Setup

1. **Backend**
   ```bash
   cd backend
   python -m venv venv
   source venv/bin/activate  # Windows: venv\Scripts\activate
   pip install -r requirements-dev.txt
   uvicorn src.main:app --reload
   ```

2. **Frontend**
   ```bash
   cd frontend
   npm install
   npm run dev
   ```

3. **Local Testing**
   - Use DynamoDB Local for database
   - Mock Amazon Bedrock responses
   - Use environment variables for config

### Testing Strategy

1. **Unit Tests**
   - Backend: pytest with 80%+ coverage
   - Frontend: Jest + React Testing Library
   - Test all business logic
   - Mock external dependencies

2. **Integration Tests**
   - API endpoint testing
   - Database operations
   - Authentication flows
   - End-to-end user journeys

3. **Performance Tests**
   - Load testing with Locust
   - Lambda cold start measurement
   - API response time benchmarks
   - Database query performance

### CI/CD Pipeline

1. **Continuous Integration**
   - Run tests on every commit
   - Lint code (pylint, eslint)
   - Type checking (mypy, TypeScript)
   - Security scanning (Snyk, Bandit)

2. **Continuous Deployment**
   - Auto-deploy to dev on main branch
   - Manual approval for production
   - Blue-green deployment
   - Automatic rollback on errors

3. **Monitoring**
   - Deployment success/failure alerts
   - Performance regression detection
   - Error rate monitoring
   - User impact analysis

## Risk Mitigation

### Technical Risks

1. **AI Response Quality**
   - Risk: Inconsistent or poor roadmap quality
   - Mitigation: Prompt engineering, response validation, human review
   - Fallback: Template-based roadmaps

2. **External API Reliability**
   - Risk: Job market APIs unavailable
   - Mitigation: Multiple data sources, caching, graceful degradation
   - Fallback: Use cached data, show warning to users

3. **Cold Start Latency**
   - Risk: Slow Lambda cold starts
   - Mitigation: Provisioned concurrency, function warming
   - Fallback: Loading indicators, async processing

### Business Risks

1. **User Adoption**
   - Risk: Low user engagement
   - Mitigation: User feedback loops, iterative improvements
   - Strategy: Focus on Tier-2/3 colleges, partnerships

2. **Data Accuracy**
   - Risk: Outdated or incorrect market data
   - Mitigation: Regular data refresh, user feedback
   - Strategy: Disclaimers, confidence scores

3. **Cost Overruns**
   - Risk: AWS costs exceed budget
   - Mitigation: Cost monitoring, alerts, usage limits
   - Strategy: Optimize queries, cache aggressively

## Success Metrics & KPIs

### Technical Metrics

1. **Performance**
   - API response time: <500ms (p95)
   - Page load time: <2s
   - Lambda cold start: <1s
   - Database query time: <100ms

2. **Reliability**
   - Uptime: >99.5%
   - Error rate: <1%
   - Successful deployments: >95%

3. **Scalability**
   - Concurrent users: 1000+
   - Requests per second: 500+
   - Database throughput: 1000 RCU/WCU

### Business Metrics

1. **User Engagement**
   - Daily active users: 1000+
   - Average session duration: 10+ minutes
   - Return rate: 40%+
   - Feature adoption: 60%+

2. **User Satisfaction**
   - NPS score: >40
   - User rating: 4.2/5+
   - Roadmap completion: 30%+
   - Positive feedback: 70%+

3. **Growth**
   - Monthly user growth: 20%+
   - Referral rate: 30%+
   - Social media engagement: 5%+

---

**Document Version**: 1.0  
**Last Updated**: February 2026  
**Status**: Draft for Review  
**Next Review**: Before Development Sprint 1
