# Welcome to the Matcha AI Documentation Wiki

## Project Overview
**Matcha AI** is a state-of-the-art, distributed intelligence platform engineered for automated sports analytics, with a primary focus on football (soccer). The platform leverages advanced computer vision, deep learning, and generative AI to transform raw match footage into actionable insights, professional-grade highlight reels, and detailed performance narratives.

The mission of Matcha AI is to democratize high-level sports analytics by providing a scalable, modular infrastructure that can be deployed across various environments—from local coaching setups to cloud-based broadcast pipelines.

## Core Pillars of the Platform

### 1. Automated Vision Intelligence
The system utilizes a specialized 5-phase inference pipeline to analyze video streams. By combining YOLOv8-based object detection with Kalman-filtered tracking and homography projection, Matcha AI achieves high-precision ball and player tracking, even in complex, high-motion broadcast environments.

### 2. Generative Narratives
Integrating Large Language Models (LLMs) such as Google Gemini 2.0 Flash, the platform synthesizes raw tracking data into vivid, contextual commentaries and match summaries. This provides a human-like understanding of the match dynamics, moving beyond simple statistical output.

### 3. Distributed Orchestration
Matcha AI is built on a robust monorepo architecture, utilizing a NestJS orchestrator to manage the lifecycle of analysis jobs. This service-oriented approach ensures that compute-heavy inference tasks are isolated from the user-facing web and mobile applications, ensuring high availability and responsiveness.

## Key Technical Specifications
*   **Frontend**: Next.js 14 / React 18 / Tailwind CSS
*   **Mobile**: React Native / Expo
*   **Orchestrator**: NestJS (TypeScript) / PostgreSQL / Prisma
*   **Inference Engine**: Python 3.10+ / PyTorch / OpenCV / YOLOv8
*   **Infrastructure**: Turbo (Monorepo Management) / Docker

## Essential Documentation
To navigate the technical depths of the project, please refer to the following dedicated sections:

*   [[Architecture]] — A deep dive into the 5-phase inference pipeline and system data flow.
*   [[Security Protocol]] — Details on our "Security-by-Design" implementation, including mitigations for Log Injection and Path Traversal.
*   [[Setup Guide]] — Comprehensive instructions for engineers to initialize the development environment across all services.
*   [[API Reference]] — Technical documentation for HTTP endpoints and real-time WebSocket events.

## Contributing to Matcha AI
We welcome contributions from the engineering community. Please ensure that all contributions adhere to our formatting standards (Black for Python, Prettier/ESLint for TypeScript) and include relevant unit tests for new features.
