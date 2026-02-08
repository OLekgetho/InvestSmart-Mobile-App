# InvestSmart Mobile App

[![Expo](https://img.shields.io/badge/Expo-51+-purple)](https://expo.dev)
[![React Native](https://img.shields.io/badge/React%20Native-0.75+-blue)](https://reactnative.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-Latest-blue)](https://www.typescriptlang.org/)
[![NativeWind](https://img.shields.io/badge/Styling-NativeWind-38BDF8)](https://www.nativewind.dev)
[![Java](https://img.shields.io/badge/Java-17%2B-orange)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen)](https://spring.io/projects/spring-boot)
[![Maven](https://img.shields.io/badge/Maven-3.9%2B-blue)](https://maven.apache.org/)
[![Docker](https://img.shields.io/badge/Docker-Ready-blue)](https://www.docker.com/)
[![Python](https://img.shields.io/badge/Python-3.9%2B-blue)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100%2B-009688)](https://fastapi.tiangolo.com/)
[![yfinance](https://img.shields.io/badge/yfinance-Latest-green)](https://pypi.org/project/yfinance/)
![Code](https://custom-icon-badges.demolab.com/github/languages/code-size/OLEKGETHO/InvestSmart-YFinance-API?logo=file-code&logoColor=white)

## 🎥 App Demo

<p align="center">
  <img src="https://raw.githubusercontent.com/OLekgetho/InvestSmart-React-Native/Prod/InvestSmart%20Demo.gif" width="250" style="margin: 0 10px; border-radius: 15px;" />
  <img src="https://raw.githubusercontent.com/OLekgetho/InvestSmart-React-Native/Prod/InvestSmart%20Demo%20part%202.gif" width="250" style="margin: 0 10px; border-radius: 15px;" />
</p>

## Overview

InvestSmart is a cross-platform mobile investment app built with React Native and Expo. It provides users with financial market information, portfolio overview, and investment insights using the InvestSmart backend services.

This app serves as the user-facing frontend of the InvestSmart ecosystem and communicates with your Spring Boot backend to display data, interact with user accounts, and present market information in a mobile-friendly UI.

This app communicates exclusively with the Spring Boot backend, which orchestrates business logic and financial data retrieval.

### System Architecture

*The InvestSmart application follows a multi-backend architecture:*

```sh
┌─────────────────────┐
│  React Native App   │
│  (Expo Go)          │
└─────────▲───────────┘
          │ 
          │
┌─────────┴───────────┐
│  Spring Boot API    │
│  (Main Backend)     │
│                     │
│ - Business Logic    │
│ - Users             │
│ - Portfolios        │
│ - Validation        │
└─────────▲───────────┘
          │ REST API
          │
┌─────────┴───────────┐
│ Python YFinance API │
│                     │
│ - Market Data       │
│ - Historical Prices │
│ - Data Formatting   │
└─────────▲───────────┘
          │
          │ yfinance
          │
┌─────────┴───────────┐
│ Yahoo Finance       │
│ (External Provider) │
└─────────────────────┘

```

# InvestSmart – React Native Mobile App

## Quick Start
### Prerequisites

* Node.js (LTS recommended)
* npm or yarn
* Expo CLI
* Expo Go app (for physical device testing)

### Local Development

```sh
# 1. Clone the repository
git clone https://github.com/OLekgetho/InvestSmart-React-Native.git
cd InvestSmart-React-Native

# 2. Install dependencies
npm install

# 3. Start the Expo development server
npx expo start
```

## Project Structure

```sh
InvestSmart/
├── .github/workflows/          # CI/CD pipelines
├── .mvn/wrapper/               # Maven wrapper
├── src/
│   ├── main/
│   │   ├── java/               # Controllers, Services, Repositories, Configs
│   │   └── resources/          # application.yml, static files
│   └── test/                   # Tests
├── Dockerfile                  # Container image definition
├── docker-compose.yml          # Local stack (app + db)
├── docker.env / dockers.env    # Environment variables examples
├── pom.xml                     # Dependencies & build config
├── mvnw / mvnw.cmd             # Maven wrappers
└── README.md                   # ← You are here
```

# InvestSmart – Spring Boot Backend

## Quick Start
### Prerequisites

- Java 17+ (JDK)
- Maven 3.9+ (or use included `mvnw`)
- Docker & docker-compose (recommended)

### Docker (Recommended for Production/Testing)

```sh
# Start everything with docker-compose
docker-compose up -d --build

# Or build & run just the app
docker build -t investsmart-backend .
docker run -d -p 8080:8080 --env-file docker.env investsmart-backend
```

# InvestSmart – YFinance Python Backend

## Project Structure

```sh
InvestSmart-YFinance-API/
├── main.py                 # FastAPI application entry point
├── requirements.txt        # Python dependencies
├── Dockerfile              # Docker container definition
├── .dockerignore
├── models/                 # Pydantic models for request/response validation
├── formats/                # Data formatting & transformation helpers
├── .github/workflows/      # CI/CD pipelines (GitHub Actions)
└── .idea/                  # PyCharm config (gitignore recommended)
```

## Quick Start
### Prerequisites

* Python 3.9+
* pip
* (optional) Docker

### Local Development

```sh
# 1. Clone the repository
git clone https://github.com/OLekgetho/InvestSmart-YFinance-API.git
cd InvestSmart-YFinance-API

# 2. Create & activate virtual environment (recommended)
python -m venv venv
source venv/bin/activate    # Linux/macOS
venv\Scripts\activate       # Windows

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the API (development mode with auto-reload)
uvicorn main:app --reload --port 8000
```

## Feedback & Contributions

Contributions, suggestions, and improvements are welcome.
If you’d like to extend this service, optimize performance, or integrate additional data sources, feel free to open an issue or submit a pull request.


#### *Made with ❤️ © 2025–2026 Ofentse Lekgetho*
