# BuildSaarthi – Requirements Document

## 1. Project Overview

BuildSaarthi is an AI-powered platform that helps students and early-stage developers convert raw ideas into structured, build-ready system plans. It acts as a virtual mentor that generates workflows, architecture, tech stack recommendations, and PPT-ready explanations.

---

## 2. Objectives

- Help users refine raw ideas into clear system plans
- Recommend appropriate tech stacks with justification
- Generate workflows and architecture diagrams
- Provide step-by-step development roadmaps
- Produce PPT-ready content for hackathon submissions
- Improve developer productivity and learning

---

## 3. Functional Requirements

### 3.1 Idea Input & Analysis
- Users can enter a project idea in text form
- System analyzes idea using AI
- System asks guided clarification questions

### 3.2 Tech Stack Recommendation
- Suggest frontend, backend, and database technologies
- Provide reasoning for each recommendation
- Offer alternative stack options

### 3.3 Workflow & Architecture Generation
- Generate system workflow
- Map frontend–backend–database interactions
- Create high-level architecture structure

### 3.4 Build Roadmap
- Provide step-by-step development plan
- Organize tasks into logical phases

### 3.5 PPT Outline Generation
- Auto-generate hackathon-ready slide structure
- Include problem, solution, architecture, and impact

### 3.6 User Management (Optional)
- User authentication via AWS Cognito
- Save and retrieve previous plans

---

## 4. Non-Functional Requirements

### Performance
- Response generation within a few seconds
- Scalable serverless architecture

### Usability
- Simple and beginner-friendly interface
- Clear and structured outputs

### Scalability
- AWS serverless infrastructure
- Support multiple concurrent users

### Security
- Secure API communication
- User authentication and data protection

---

## 5. System Requirements

### Frontend
- React / HTML + CSS
- Responsive web interface

### Backend
- AWS Lambda (Python)
- AWS API Gateway

### AI Services
- Amazon Bedrock / LLM integration

### Database
- Amazon DynamoDB

### Hosting
- AWS Amplify or Amazon S3

### Authentication
- AWS Cognito (optional)

---

## 6. Assumptions & Constraints

- Users have internet access
- AWS services are available
- MVP focuses on core features only
- Diagrams may initially be text-based

---

## 7. Future Enhancements

- Visual diagram auto-generation
- Multi-language support
- Collaboration features
- Mobile application
