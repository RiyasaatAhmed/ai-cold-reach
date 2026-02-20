# Product Requirements Document (PRD): ColdReach AI

## 1. Executive Summary

- **Problem Statement**: Job seekers and B2B founders struggle to get replies to LinkedIn cold outreach because generic, templated messages are often ignored by high-value targets.
- **Proposed Solution**: ColdReach AI is a micro SaaS that generates highly personalized LinkedIn cold DMs and follow-ups. It combines the user's specific background and value proposition with the target profile's details using the Gemini LLM.
- **Success Criteria**: 
  - Acquire 4 paying clients per month.
  - Achieve a high user retention rate by demonstrating increased LinkedIn reply rates for users.

---

## 2. User Experience & Functionality

- **User Personas**: 
  - *Job Seekers*: Looking to connect with recruiters, hiring managers, or potential referrers.
  - *B2B Founders/Sales*: Looking to generate leads, book meetings, and connect with potential clients or partners.
- **User Stories**: 
  - `As a user, I want to input my own professional summary and value proposition so that the AI understands my background.`
  - `As a user, I want to input target profile details (e.g., job title, company, recent posts, or bio) so that the message is tailored specifically to them.`
  - `As a user, I want to generate a personalized cold DM and a sequence of follow-up messages so that I don't have to write them from scratch.`
  - `As a user, I want to regenerate or tweak the tone of the message so that it matches my personal style and the context of the outreach.`
- **Acceptance Criteria**:
  - Users can securely save their personal profile data and update it at any time.
  - Users are provided a clean, intuitive form to input the target's information.
  - The system returns a primary outreach message and at least two follow-up variations within 5 seconds.
  - Generated messages must explicitly incorporate both the sender's unique value and the recipient's specific details, avoiding generic filler.
- **Non-Goals for MVP**: 
  - Automated LinkedIn sending or full scraping (users will manually copy-paste to comply with LinkedIn terms of service).
  - Multi-channel outreach (e.g., Email, Twitter/X).

---

## 3. AI System Requirements

- **Tool Requirements**: 
  - **Gemini LLM API**: Used for all text generation and personalization tasks.
- **Prompt Architecture**: 
  - Must use a structured prompt chain combining:
    1. Systemic instructions (roleplay as an expert B2B copywriter/recruiter).
    2. User context (sender's value prop).
    3. Target context (recipient's details).
    4. Strict length, formatting, and tone constraints.
- **Evaluation Strategy**: 
  - **Relevance Check**: 100% of generated messages must successfully mention at least one specific detail from the target's profile.
  - **Length Constraint**: Messages must offer a variant under 300 characters (for LinkedIn connection requests) and slightly longer variants for InMails/DMs.

---

## 4. Technical Specifications

- **Architecture Overview**: 
  - Client-server model where a React SPA communicates with an Express backend via REST APIs. The backend handles business logic, interacts with the Gemini API, and manages data persistence using Prisma ORM. The entire stack is containerized for consistency across environments.
- **Technology Stack**:
  - **Frontend**: React, Vite, Tailwind CSS v4, Shadcn UI, Tanstack Query (React Query), Jest, TypeScript, Docker.
  - **Backend**: Node.js, Express.js, Prisma ORM, TypeScript, Docker.
  - **Database**: PostgreSQL, Docker.
  - **Payment Gateway**: Dodo Payments.
  - **LLM/AI**: Google Gemini API.
- **System Entities (Database Schema)**:
  - **User**: Stores authentication details, account tier, and the user's specific value proposition/summary.
  - **Subscription**: Links the User to their Dodo Payments subscription status (e.g., active, past_due) and tracks generation limits.
  - **TargetProfile**: Stores the scraped or manually entered details of the person being contacted (Name, Job Title, Company, Bio, etc.). Links to the User who created it.
  - **GeneratedMessage**: Stores the prompt inputs, the Gemini output (primary DM + follow-ups), and links to both the User and the TargetProfile for history tracking.
- **Integration Points**: 
  - **Gemini API**: Backend integration for prompt execution and response parsing.
  - **Authentication**: JWT-based or session-based mechanism to manage user accounts and subscription limits.
  - **PostgreSQL**: Stores user profiles, target profiles, and generated message histories.
  - **Dodo Payments**: Payment gateway integration for handling subscriptions to support the 4 clients/month success criteria.
- **Security & Privacy**: 
  - Secure storage of user data, passwords, and API keys using environment variables and encryption.
  - Strict CORS policies and rate limiting on generation endpoints to prevent abuse and manage API costs.

---

## 5. Risks & Roadmap

- **Phased Rollout**: 
  - **Phase 1 (MVP)**: Manual input of target data, simple generation of 1 DM + 2 follow-ups, basic user auth, and saved user profiles.
  - **Phase 1.1**: History tracking of generated messages, ability to save favorite templates, and fine-grained tone tweaking.
  - **Phase 2.0**: Chrome extension for one-click target data extraction directly from LinkedIn profile pages.
- **Technical Risks**: 
  - **Gemini API Latency/Rate Limits**: Mitigated by implementing loading states, retry logic, and graceful UI error handling using Tanstack Query on the frontend.
  - **Prompt Drift**: Mitigated by regular evaluation of prompts to ensure Gemini doesn't start producing generic or hallucinated content over time.
  - **Docker Setup Complexity**: Mitigated by maintaining a robust `docker-compose.yml` that seamlessly spins up the frontend, backend, and database for both local development and production.
