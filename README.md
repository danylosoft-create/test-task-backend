# Content Moderation Module

This project implements a **Content Moderation Module** in NestJS that analyzes user-submitted content for inappropriate material using AI.

---

## Setup Instructions

## Run locally:

npm install

set up .env with your:
DATABASE_URL
OPENAI_API_KEY
PORT = 3000
REDIS_PORT
REDIS_HOST

npx prisma generate
npx prisma migrate dev --name init

npm run start

## OR run with Docker:

Run PostgreSQL, Redis, and the app via Docker:
You can paste your API key in docker-compose.yml (OPENAI_API_KEY)
docker-compose up --build -d

## IF you have API key, don't forget to uncomment res and comment mock variables in the ai-moderation.service.ts  


## API Documentation

Base URL: http://localhost:3000/api/moderation


1. Analyze Content
POST /analyze

Description:
Analyze user-submitted content using AI for inappropriate material. Returns moderation result including flagged status, severity, categories, and scores.

Request Body
{
  "content": "This is the text to analyze",
  "contentType": "text",
  "requestId": "optional-request-id"
}

Response
{
  "id": "123e4567-e89b-12d3-a456-426614174000",
  "flagged": false,
  "severity": "low",
  "categories": ["harassment", "hate"],
  "scores": {
    "harassment": 0.0001,
    "hate": 0.0001
  },
  "content": "This is the text to analyze"
}

2. Get Moderation Result by ID
GET /results/:id

Description:
Retrieve the moderation result for a specific piece of content using its unique ID.

Response

{
  "id": "123e4567-e89b-12d3-a456-426614174000",
  "flagged": false,
  "severity": "low",
  "categories": ["harassment", "hate"],
  "scores": {
    "harassment": 0.0001,
    "hate": 0.0001
  },
  "content": "This is the text to analyze"
}

3. Get Statistics
GET /stats?days=7

Description:
Retrieve statistics of content moderation results for the last N days. Returns the total number of analyzed items and how many were flagged each day.

Response

[
  {
    "date": "2025-08-28",
    "total": 12,
    "flagged": 3
  },
  {
    "date": "2025-08-27",
    "total": 8,
    "flagged": 2
  }
]


## Architecture Decisions

Modular Structure: The domains/content-moderation module is separated for clear responsibility boundaries.

Service Layer: ModerationService handles core logic, AiModerationService integrates with OpenAI, and ModerationRepository interacts with Prisma/PostgreSQL.

Database: PostgreSQL is used to store moderation results, with Prisma as the ORM.

Caching: Redis caches statistics (stats) for 1 hour to reduce database load.

Error Handling & Logging: NestJS Logger is used for logging errors and key events.

Integration with OpenAI: OpenAI Moderation API is used for content analysis, with a mock variable for local testing.

Testing: Unit and integration tests cover critical service and controller logic.


## Resources / Documentation Consulted

- [NestJS Official Documentation](https://docs.nestjs.com/)  
- [Prisma Documentation](https://www.prisma.io/docs/)  
- [OpenAI API Reference](https://platform.openai.com/docs/api-reference)  
- [Redis Official Documentation](https://redis.io/documentation)  
- [Jest Testing Framework](https://jestjs.io/docs/getting-started)  
- [Supertest for Integration Testing](https://www.npmjs.com/package/supertest)  