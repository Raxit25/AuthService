# AuthService

A production-minded, stateless Authentication & Authorization Microservice built with **Java** and **Spring Boot**. This service acts as an identity provider within a microservice architecture, handling user registration, secure credential validation, JWT access token generation, and database-backed refresh token rotation.

## Technical Highlights

* **Stateless Token Security:** Implements JWT-based authentication using custom filter chains (`JwtAuthFilter`) integrated into Spring Security.
* **Refresh Token Lifecycle Management:** Features database-persisted refresh tokens (`RefreshTokenService`, `RefreshTokenRepository`) allowing secure token regeneration and session management.
* **Decoupled Architecture:** Follows a clean multi-tier structure separating API Controllers, DTO request/response models, Domain Entities, Spring Data JPA Repositories, and Business Logic Services.
* **Role-Based Access Control (RBAC):** Supports granular user authorization mapped to `UserInfo` entities via user roles.

## Tech Stack

* **Language & Framework:** Java, Spring Boot, Spring Security
* **Authentication & Tokens:** JSON Web Tokens (JWT), BCrypt Password Hashing
* **Persistence & ORM:** Spring Data JPA / Hibernate, Relational Database (H2 / PostgreSQL / MySQL)
* **Data Transfer Objects:** Jackson, Lombok (DTOs for requests and responses)

## Project Structure

```text
src/main/java/org/example/
├── App.java                         # Spring Boot Application Entry Point
├── auth/                            # Security Configuration & Filters
│   ├── JwtAuthFilter.java           # Intercepts requests & validates JWT tokens
│   ├── SecurityConfig.java          # Spring Security filter chain & endpoints access rules
│   └── UserConfig.java              # Security bean configurations (PasswordEncoder, AuthManager)
├── controller/                      # REST APIs
│   ├── AuthController.java          # Registration & Authentication endpoints
│   └── TokenController.java         # Refresh Token management & token generation
├── entities/                        # JPA Database Entities
│   ├── UserInfo.java                # User identity details & credentials
│   ├── UserRole.java                # Security roles & permissions mapping
│   └── RefreshToken.java            # Refresh token entity with expiration tracking
├── model/                           # User Data Models
│   └── UserInfoDto.java             # User account transfer object
├── repository/                      # Spring Data JPA Repositories
│   ├── UserRepository.java          # User persistence operations
│   └── RefreshTokenRepository.java  # Refresh token persistence operations
├── request/                         # Request Payloads (DTOs)
│   ├── AuthRequestDTO.java          # Login payload (username/password)
│   └── RefreshTokenRequestDTO.java  # Token refresh payload
├── response/                        # Response Payloads (DTOs)
│   └── JwtResponseDTO.java          # JWT Access Token & Refresh Token payload
└── services/                        # Core Business Logic Layer
    ├── JwtService.java              # JWT generation, signing, claims & validation
    ├── RefreshTokenService.java     # Creation, rotation, and verification of refresh tokens
    ├── CustomUserDetails.java       # UserDetails implementation for Spring Security
    └── UserDetailsServiceImpl.java  # Custom UserDetailsService loading user data
