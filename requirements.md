# AI Career Reality Checker - Requirements Document

## Project Overview

The AI Career Reality Checker is an intelligent platform designed to bridge the gap between student career aspirations and real-world job market realities. By leveraging AI-powered analysis and real-time market data, the platform provides students with an objective assessment of their career goals through a proprietary "Reality Gap Score" and generates personalized, actionable roadmaps to achieve their objectives.

## Problem Statement

### Current Challenges

1. **Unrealistic Expectations**: Students, particularly from Tier-2 and Tier-3 institutions, often develop career expectations influenced by social media success stories, leading to:
   - Inflated salary expectations
   - Underestimation of required skills and experience
   - Unrealistic timelines for career transitions
   - Poor understanding of market competition

2. **Information Asymmetry**: Limited access to accurate, real-time job market data results in:
   - Misalignment between acquired skills and market demands
   - Wasted time on irrelevant learning paths
   - Disappointment and career dissatisfaction
   - High dropout rates from chosen career paths

3. **Lack of Personalized Guidance**: Generic career advice fails to account for:
   - Individual skill levels and learning pace
   - Current market conditions
   - Regional job availability
   - Personal constraints and timelines

## Objectives

### Primary Objectives

1. Provide data-driven career reality assessments through the Reality Gap Score (0-100 scale)
2. Generate personalized, achievable career roadmaps based on individual profiles
3. Educate users about realistic skill requirements, timelines, and salary expectations
4. Reduce career-related disappointment and improve decision-making quality

### Secondary Objectives

1. Build a comprehensive database of career paths, skills, and market trends
2. Create a scalable, serverless platform capable of handling high user volumes
3. Establish a feedback loop for continuous improvement of recommendations
4. Foster a community of informed career decision-makers

## Scope

### In Scope

1. Career goal analysis for technology and business roles
2. Reality Gap Score calculation and visualization
3. Personalized roadmap generation with learning resources
4. Alternative career path suggestions
5. Skill gap identification and comparison
6. Market demand and salary range analysis
7. User profile management and progress tracking
8. Free learning resource curation and recommendation

### Out of Scope (Phase 1)

1. Job application tracking and management
2. Direct employer connections or job postings
3. Paid course recommendations or affiliate partnerships
4. Resume building and optimization tools
5. Interview preparation modules
6. Mentor matching services
7. International job market analysis (focus on Indian market initially)

## User Personas

### Persona 1: Aspiring Software Developer - Priya

**Demographics**
- Age: 21
- Education: 3rd year B.Tech (Computer Science), Tier-3 college
- Location: Tier-2 city in India

**Goals**
- Land a software developer role at a product company
- Expected salary: ₹15-20 LPA
- Timeline: 6 months after graduation

**Pain Points**
- Confused by conflicting advice on social media
- Unsure which technologies to focus on
- Lacks understanding of real interview expectations
- Limited exposure to industry-standard projects

**Needs**
- Clear skill requirements for target roles
- Realistic salary expectations
- Structured learning path
- Project ideas to build portfolio

### Persona 2: Career Switcher - Rahul

**Demographics**
- Age: 27
- Education: MBA (Marketing)
- Current Role: Marketing Executive (3 years experience)
- Location: Metropolitan city

**Goals**
- Transition to Product Management
- Expected salary: ₹25-30 LPA
- Timeline: 12 months

**Pain Points**
- Uncertain about transferable skills
- Worried about starting salary after switch
- Doesn't know if timeline is realistic
- Overwhelmed by PM learning resources

**Needs**
- Assessment of current skills vs PM requirements
- Realistic transition timeline
- Structured learning path leveraging existing skills
- Understanding of entry-level PM salaries for switchers

### Persona 3: Early Professional - Anjali

**Demographics**
- Age: 24
- Education: B.Tech (IT)
- Current Role: Junior Developer (1.5 years experience)
- Location: Tier-1 city

**Goals**
- Move to Data Science role
- Expected salary: ₹18-22 LPA
- Timeline: 8 months

**Pain Points**
- Unsure if coding background is sufficient
- Confused about math/statistics requirements
- Doesn't know if salary expectations are realistic
- Worried about competition from specialized candidates

**Needs**
- Gap analysis between current and required skills
- Realistic assessment of competition level
- Prioritized learning path
- Portfolio project recommendations

## Functional Requirements

### FR1: User Management

**FR1.1** - User Registration and Authentication
- Users shall register using email and password
- System shall support OAuth integration (Google, LinkedIn)
- Users shall verify email before accessing full features
- System shall implement secure password reset functionality

**FR1.2** - User Profile Management
- Users shall create and maintain detailed profiles including:
  - Current education level and institution
  - Work experience and current role
  - Existing skills with proficiency levels
  - Completed projects and certifications
  - Career goals and preferences
- Users shall update profile information at any time
- System shall track profile completion percentage

### FR2: Career Goal Analyzer

**FR2.1** - Career Goal Input
- Users shall input desired career role from predefined list or custom entry
- Users shall specify expected salary range
- Users shall define target timeline (in months)
- Users shall indicate preferred work mode (remote/hybrid/onsite)
- Users shall select target companies or company types

**FR2.2** - Market Data Analysis
- System shall fetch real-time job market data for specified role
- System shall analyze required skills from job postings
- System shall determine average experience requirements
- System shall calculate salary ranges based on experience levels
- System shall assess market demand and competition levels

**FR2.3** - Output Generation
- System shall display comprehensive role requirements including:
  - Core technical skills with importance weights
  - Soft skills and domain knowledge
  - Typical experience range
  - Educational qualifications
  - Common certifications
- System shall show market statistics:
  - Number of active job postings
  - Average salary range by experience level
  - Top hiring companies
  - Geographic distribution of opportunities

### FR3: Reality Gap Score Calculation

**FR3.1** - Score Components
- System shall calculate Reality Gap Score (0-100) based on:
  - **Skill Match (40%)**: Comparison of user skills vs required skills
  - **Experience Level (30%)**: User experience vs typical requirements
  - **Time Feasibility (20%)**: Realistic assessment of timeline
  - **Salary Realism (10%)**: Expected vs market salary alignment

**FR3.2** - Score Interpretation
- System shall categorize scores into ranges:
  - 0-30: High Reality Gap (Significant adjustments needed)
  - 31-60: Moderate Reality Gap (Achievable with focused effort)
  - 61-85: Low Reality Gap (Well-aligned expectations)
  - 86-100: Excellent Alignment (Ready to pursue)

**FR3.3** - Score Visualization
- System shall display score with visual indicators (color-coded)
- System shall show breakdown of each component
- System shall highlight specific gap areas
- System shall provide comparison with similar user profiles

### FR4: Skill & Market Comparison Dashboard

**FR4.1** - Skill Comparison View
- System shall display side-by-side comparison:
  - User's current skills vs required skills
  - Skill proficiency levels (Beginner/Intermediate/Advanced)
  - Missing critical skills highlighted
  - Partially matching skills with gap indicators

**FR4.2** - Experience & Portfolio Analysis
- System shall compare:
  - User's projects vs expected portfolio quality
  - Work experience vs typical requirements
  - Certifications vs industry standards
  - Educational background vs role requirements

**FR4.3** - Timeline Gap Visualization
- System shall show realistic timeline vs user expectation
- System shall break down time required for:
  - Skill acquisition
  - Project building
  - Interview preparation
  - Job search duration

**FR4.4** - Salary Reality Check
- System shall display:
  - User's expected salary vs market range
  - Salary progression timeline
  - Factors affecting salary (location, company type, experience)
  - Realistic starting salary for user's profile

### FR5: AI Roadmap Generator

**FR5.1** - Personalized Learning Path
- System shall generate structured learning path including:
  - Prioritized skill acquisition sequence
  - Estimated time for each skill (hours/weeks)
  - Difficulty level indicators
  - Prerequisites and dependencies

**FR5.2** - Project Recommendations
- System shall suggest 3-5 portfolio projects:
  - Aligned with target role requirements
  - Appropriate for user's current skill level
  - Include project descriptions and tech stack
  - Provide complexity ratings

**FR5.3** - Resource Curation
- System shall recommend free learning resources:
  - Online courses (YouTube, Coursera, edX)
  - Documentation and tutorials
  - Practice platforms (LeetCode, HackerRank)
  - Community resources (GitHub, Stack Overflow)
- Resources shall be tagged by skill and difficulty

**FR5.4** - Timeline Planning
- System shall create week-by-week roadmap
- System shall set realistic milestones
- System shall include buffer time for practice
- System shall account for user's available hours per week

**FR5.5** - Progress Tracking
- Users shall mark completed learning modules
- Users shall update acquired skills
- System shall recalculate Reality Gap Score based on progress
- System shall adjust roadmap dynamically

### FR6: Alternative Career Suggestions

**FR6.1** - Alternative Role Identification
- System shall suggest 3-5 alternative roles when:
  - Reality Gap Score is below 40
  - Timeline is unrealistic (>2x required time)
  - Skill gap is too large (>60% missing skills)

**FR6.2** - Alternative Role Analysis
- For each alternative, system shall provide:
  - Role description and responsibilities
  - Why it's a better fit (matching skills highlighted)
  - Reality Gap Score for alternative
  - Career progression path
  - Transition difficulty rating

**FR6.3** - Comparison View
- System shall allow comparison between:
  - Original goal vs alternatives
  - Reality Gap Scores
  - Required effort and timeline
  - Salary expectations and growth potential

### FR7: Dashboard and Reporting

**FR7.1** - User Dashboard
- System shall display personalized dashboard with:
  - Current Reality Gap Score
  - Progress indicators
  - Upcoming milestones
  - Recommended next actions
  - Learning streak and statistics

**FR7.2** - Analytics and Insights
- System shall provide insights:
  - Time spent on learning
  - Skills acquired over time
  - Score improvement trends
  - Comparison with peer group

**FR7.3** - Export Functionality
- Users shall export roadmap as PDF
- Users shall export skill comparison report
- Users shall share progress with mentors/peers

## Non-Functional Requirements

### NFR1: Performance

- System shall respond to user queries within 3 seconds (95th percentile)
- AI roadmap generation shall complete within 10 seconds
- Dashboard shall load within 2 seconds
- System shall support 1000 concurrent users without degradation
- API response time shall not exceed 500ms for data retrieval

### NFR2: Scalability

- Architecture shall support horizontal scaling
- System shall handle 10,000+ users in Phase 1
- Database shall efficiently manage 100,000+ career profiles
- System shall scale to 100,000+ users without architectural changes

### NFR3: Availability

- System shall maintain 99.5% uptime
- Planned maintenance windows shall not exceed 4 hours/month
- System shall implement graceful degradation for non-critical features
- Critical user data shall be backed up daily

### NFR4: Security

- All data transmission shall use HTTPS/TLS 1.3
- User passwords shall be hashed using bcrypt (cost factor 12)
- API endpoints shall implement rate limiting (100 requests/minute/user)
- System shall comply with data protection regulations
- Sensitive data shall be encrypted at rest
- Session tokens shall expire after 24 hours of inactivity

### NFR5: Usability

- Interface shall be intuitive with minimal learning curve
- System shall be responsive (mobile, tablet, desktop)
- Forms shall provide real-time validation
- Error messages shall be clear and actionable
- System shall support English language (Hindi in future phases)

### NFR6: Maintainability

- Code shall follow industry-standard style guides
- System shall have comprehensive API documentation
- Infrastructure shall be defined as code (IaC)
- Logging shall capture all critical operations
- System shall implement health check endpoints

### NFR7: Reliability

- System shall implement retry logic for external API calls
- Failed operations shall not corrupt user data
- System shall gracefully handle AI service unavailability
- Data consistency shall be maintained across all operations

## Assumptions

1. Users have basic internet connectivity and access to modern web browsers
2. Job market data APIs are available and provide accurate information
3. Users are honest in self-assessment of skills and experience
4. Free learning resources remain accessible and relevant
5. AWS services maintain advertised SLAs
6. Users have basic English proficiency
7. Initial focus is on Indian job market (primarily tech and business roles)
8. Users are willing to invest time in following the generated roadmap
9. Market data can be refreshed weekly without significant cost impact
10. AI model (Amazon Bedrock) provides consistent quality responses

## Constraints

### Technical Constraints

1. Must use AWS serverless architecture (Lambda, API Gateway, DynamoDB)
2. Must use Amazon Bedrock for AI capabilities (no external LLM APIs)
3. Frontend must be built with React/Next.js
4. Backend must use FastAPI (Python)
5. Must operate within AWS Free Tier limits initially

### Business Constraints

1. Phase 1 budget: Limited to AWS Free Tier + minimal paid services
2. Development timeline: 3-4 months for MVP
3. Team size: Small team (2-4 developers)
4. No paid partnerships or affiliate marketing in Phase 1
5. Must remain free for end users initially

### Regulatory Constraints

1. Must comply with data protection laws (GDPR, Indian IT Act)
2. Must not guarantee job placement or specific outcomes
3. Must include disclaimers about AI-generated advice
4. Must respect intellectual property of learning resources

### Operational Constraints

1. Limited manual curation capacity for learning resources
2. Dependency on third-party job market data providers
3. AI model costs must remain predictable and manageable
4. Support limited to email/chat (no phone support initially)

## Future Enhancements

### Phase 2 Enhancements

1. **Mentor Matching System**
   - Connect users with industry professionals
   - Scheduled mentorship sessions
   - Expert review of roadmaps and projects

2. **Community Features**
   - User forums and discussion boards
   - Study groups based on career goals
   - Peer progress sharing and motivation

3. **Advanced Analytics**
   - Predictive success modeling
   - Market trend forecasting
   - Personalized job alerts

4. **Interview Preparation Module**
   - Role-specific interview questions
   - Mock interview scheduling
   - Performance feedback and improvement tips

### Phase 3 Enhancements

1. **Resume Builder & Optimizer**
   - ATS-friendly resume templates
   - AI-powered content suggestions
   - Role-specific customization

2. **Direct Employer Integration**
   - Job application tracking
   - Company-specific preparation guides
   - Referral network building

3. **Paid Premium Features**
   - One-on-one career counseling
   - Premium course recommendations
   - Priority support and faster AI processing

4. **International Expansion**
   - Support for global job markets
   - Multi-language interface
   - Region-specific career paths

5. **Mobile Applications**
   - Native iOS and Android apps
   - Offline access to roadmaps
   - Push notifications for milestones

## Success Metrics

### User Engagement Metrics

1. **User Acquisition**
   - Target: 5,000 registered users in first 6 months
   - Monthly active users (MAU): 60% of registered users
   - User retention rate: 40% after 3 months

2. **Feature Adoption**
   - 80% of users complete Reality Gap Score assessment
   - 60% of users generate personalized roadmap
   - 40% of users track progress for at least 4 weeks
   - 30% of users explore alternative career suggestions

### Quality Metrics

1. **User Satisfaction**
   - Net Promoter Score (NPS): >40
   - Average user rating: 4.2/5 or higher
   - Roadmap usefulness rating: 4.0/5 or higher

2. **Accuracy Metrics**
   - Reality Gap Score accuracy: 75% user agreement
   - Salary prediction accuracy: ±20% of actual market rates
   - Timeline estimation accuracy: ±30% of actual time taken

### Business Impact Metrics

1. **User Outcomes**
   - 25% of active users report skill improvement after 3 months
   - 15% of users achieve career goal within predicted timeline
   - 50% of users report better understanding of career requirements

2. **Platform Performance**
   - System uptime: >99.5%
   - Average response time: <3 seconds
   - AI generation success rate: >95%

3. **Cost Efficiency**
   - AWS costs: <$500/month for first 5,000 users
   - Cost per active user: <$0.10/month
   - AI processing cost: <$0.05 per roadmap generation

### Growth Metrics

1. **Organic Growth**
   - 30% of new users from referrals
   - Social media engagement rate: >5%
   - Content sharing rate: 20% of users

2. **Market Penetration**
   - Coverage of top 50 tech roles
   - 100+ curated learning resources per major skill
   - Partnership with 5+ educational institutions

---

**Document Version**: 1.0  
**Last Updated**: February 2026  
**Status**: Draft for Review
