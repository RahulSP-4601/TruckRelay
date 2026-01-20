# TruckRelay - Project Plan

> **Version:** 1.0  
> **Last Updated:** January 2025  
> **Status:** Planning Phase Complete

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Problem Statement](#2-problem-statement)
3. [Solution Overview](#3-solution-overview)
4. [User Stories & Flows](#4-user-stories--flows)
5. [Technical Architecture](#5-technical-architecture)
6. [Database Design](#6-database-design)
7. [API Specification](#7-api-specification)
8. [Frontend Structure](#8-frontend-structure)
9. [Guardian System](#9-guardian-system)
10. [Development Phases](#10-development-phases)
11. [Tech Stack & Tools](#11-tech-stack--tools)
12. [Free APIs & Services](#12-free-apis--services)
13. [Environment Setup](#13-environment-setup)
14. [Future Enhancements](#14-future-enhancements)

---

## 1. Executive Summary

### What is TruckRelay?

TruckRelay is a checkpoint-based load exchange system for trucking logistics. Instead of one driver traveling long distances, loads are relayed across checkpoints where drivers meet and exchange cargo.

### The Core Concept

```
Traditional: Driver A drives Dallas → Bentonville (6+ hours one way)

TruckRelay:  Driver A: Dallas → Austin (hands off load)
             Driver B: Austin → Fayetteville (hands off load)  
             Driver C: Fayetteville → Bentonville (delivers)
             
             Meanwhile, loads going the opposite direction are exchanged,
             so each driver returns home with cargo.
```

### Benefits

- **Drivers stay closer to home** — Better work-life balance
- **Reduced fatigue** — Shorter individual trips
- **Efficient routing** — Loads travel far, drivers don't
- **Continuous movement** — No empty return trips

---

## 2. Problem Statement

### Current Industry Pain Points

1. **Long-haul driver fatigue** — Drivers spend days away from home
2. **Empty miles** — Trucks often return empty after delivery
3. **Driver shortage** — Long routes make the job unappealing
4. **Inefficient routing** — No systematic relay system

### Example Scenario

A shipment needs to go from **Dallas, TX** to **Bentonville, AR** (approximately 320 miles).

**Traditional approach:**
- One driver does the entire route
- 5+ hours driving one way
- Driver either stays overnight or drives back tired
- Return trip is often empty

**TruckRelay approach:**
- Shipment is divided into legs with checkpoints
- Multiple drivers handle shorter segments
- Each driver exchanges loads at checkpoints
- Everyone returns home the same day

---

## 3. Solution Overview

### System Components

```
┌─────────────────────────────────────────────────────────────────┐
│                        TRUCKRELAY SYSTEM                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐        │
│  │   Admin     │    │   Driver    │    │   System    │        │
│  │   Portal    │    │   App       │    │   Backend   │        │
│  └──────┬──────┘    └──────┬──────┘    └──────┬──────┘        │
│         │                  │                  │                │
│         └──────────────────┼──────────────────┘                │
│                            │                                    │
│                     ┌──────▼──────┐                            │
│                     │  REST API   │                            │
│                     │  (Go + Chi) │                            │
│                     └──────┬──────┘                            │
│                            │                                    │
│                     ┌──────▼──────┐                            │
│                     │ PostgreSQL  │                            │
│                     └─────────────┘                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Key Features (MVP)

| Feature | Description |
|---------|-------------|
| **Shipment Management** | Create shipments with origin, destination, and cargo details |
| **Checkpoint System** | Define relay points along routes |
| **Leg Assignment** | Assign drivers to specific checkpoint-to-checkpoint segments |
| **Load Exchange Tracking** | Record handoffs between drivers |
| **Route Visualization** | Display routes and checkpoints on interactive maps |
| **Driver Dashboard** | Show assigned tasks, routes, and exchange details |
| **Status Tracking** | Real-time shipment progress through all legs |

### How It Works

```
Step 1: Admin creates shipment
        Dallas, TX → Bentonville, AR
        
Step 2: Admin adds checkpoints
        Checkpoint 1: Austin, TX
        Checkpoint 2: Fayetteville, AR
        
Step 3: System creates legs
        Leg 1: Dallas → Austin
        Leg 2: Austin → Fayetteville
        Leg 3: Fayetteville → Bentonville
        
Step 4: Admin assigns drivers
        Leg 1: Driver A (based in Dallas)
        Leg 2: Driver B (based in Austin)
        Leg 3: Driver C (based in Fayetteville)
        
Step 5: Execution
        - Driver A picks up load in Dallas
        - Driver A meets Driver B in Austin
        - They exchange loads (A takes B's southbound load)
        - Driver B continues north, meets Driver C
        - Process repeats until delivery
```

---

## 4. User Stories & Flows

### User Roles

| Role | Permissions |
|------|-------------|
| **Admin** | Full access — create shipments, manage checkpoints, assign drivers |
| **Driver** | View assigned legs, update status, view exchange details |

### Admin User Stories

```
As an Admin, I want to:

□ Create a new shipment with origin and destination
□ Add checkpoints along the route
□ View the route on a map with all checkpoints
□ Assign drivers to each leg of the journey
□ Monitor shipment progress in real-time
□ View all active shipments on a dashboard
□ Manage driver accounts
```

### Driver User Stories

```
As a Driver, I want to:

□ See my assigned tasks for today
□ View pickup and dropoff locations on a map
□ See which driver I'm meeting for exchange
□ Mark a leg as "started" when I begin
□ Mark a leg as "completed" when I hand off
□ View my task history
```

### User Flow Diagrams

#### Admin: Create Shipment Flow

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Login     │────▶│  Dashboard  │────▶│   Create    │
│             │     │             │     │  Shipment   │
└─────────────┘     └─────────────┘     └──────┬──────┘
                                               │
                    ┌──────────────────────────┘
                    ▼
┌─────────────────────────────────────────────────────┐
│              Enter Shipment Details                  │
│  ┌─────────────────────────────────────────────┐   │
│  │ Origin: [Dallas, TX_________________] 🔍    │   │
│  │ Destination: [Bentonville, AR_______] 🔍    │   │
│  │ Cargo: [Electronics - 500 units_____]       │   │
│  └─────────────────────────────────────────────┘   │
└──────────────────────────┬──────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────┐
│              Add Checkpoints (Map View)              │
│  ┌─────────────────────────────────────────────┐   │
│  │                    MAP                       │   │
│  │      ●Dallas                                 │   │
│  │         \                                    │   │
│  │          ◆ Austin (checkpoint 1)            │   │
│  │           \                                  │   │
│  │            ◆ Fayetteville (checkpoint 2)    │   │
│  │             \                                │   │
│  │              ●Bentonville                    │   │
│  └─────────────────────────────────────────────┘   │
│  [+ Add Checkpoint]                                 │
└──────────────────────────┬──────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────┐
│              Assign Drivers to Legs                  │
│  ┌─────────────────────────────────────────────┐   │
│  │ Leg 1: Dallas → Austin                       │   │
│  │        Driver: [Select Driver ▼]             │   │
│  │                                              │   │
│  │ Leg 2: Austin → Fayetteville                │   │
│  │        Driver: [Select Driver ▼]             │   │
│  │                                              │   │
│  │ Leg 3: Fayetteville → Bentonville           │   │
│  │        Driver: [Select Driver ▼]             │   │
│  └─────────────────────────────────────────────┘   │
│                    [Create Shipment]                │
└─────────────────────────────────────────────────────┘
```

#### Driver: Task Execution Flow

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Login     │────▶│  My Tasks   │────▶│ Task Detail │
│             │     │             │     │             │
└─────────────┘     └─────────────┘     └──────┬──────┘
                                               │
                    ┌──────────────────────────┘
                    ▼
┌─────────────────────────────────────────────────────┐
│                   Task Details                       │
│  ┌─────────────────────────────────────────────┐   │
│  │ Shipment: #SHP-001                          │   │
│  │ Cargo: Electronics - 500 units              │   │
│  │                                              │   │
│  │ Pickup: Dallas Distribution Center          │   │
│  │         123 Main St, Dallas, TX             │   │
│  │                                              │   │
│  │ Dropoff: Austin Relay Point                 │   │
│  │          456 Highway Rd, Austin, TX         │   │
│  │                                              │   │
│  │ Meet: John Smith (Driver B)                 │   │
│  │       Phone: (555) 123-4567                 │   │
│  └─────────────────────────────────────────────┘   │
│                                                     │
│  ┌─────────────────────────────────────────────┐   │
│  │                    MAP                       │   │
│  │      ●Dallas (You are here)                 │   │
│  │         \                                    │   │
│  │          ◆ Austin (Destination)             │   │
│  └─────────────────────────────────────────────┘   │
│                                                     │
│  Status: [Pending]                                  │
│                                                     │
│         [🚀 Start Trip]                            │
└──────────────────────────┬──────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────┐
│               Trip In Progress                       │
│                                                     │
│  Status: [In Transit]                               │
│  Started: 10:30 AM                                  │
│                                                     │
│  ┌─────────────────────────────────────────────┐   │
│  │                    MAP                       │   │
│  │         ● (Live location)                   │   │
│  │          \                                   │   │
│  │           ◆ Austin                          │   │
│  └─────────────────────────────────────────────┘   │
│                                                     │
│         [✓ Complete & Hand Off]                    │
└─────────────────────────────────────────────────────┘
```

---

## 5. Technical Architecture

### System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         CLIENT LAYER                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌─────────────────┐         ┌─────────────────┐              │
│   │   Admin Web     │         │   Driver Web    │              │
│   │   (React + TS)  │         │   (React + TS)  │              │
│   │                 │         │                 │              │
│   │  • Dashboard    │         │  • Task List    │              │
│   │  • Shipments    │         │  • Task Detail  │              │
│   │  • Map View     │         │  • Map View     │              │
│   │  • Drivers      │         │  • Status Update│              │
│   └────────┬────────┘         └────────┬────────┘              │
│            │                           │                        │
│            └───────────┬───────────────┘                        │
│                        │ HTTP/REST                              │
└────────────────────────┼────────────────────────────────────────┘
                         │
┌────────────────────────┼────────────────────────────────────────┐
│                        ▼                                        │
│                 API GATEWAY LAYER                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌─────────────────────────────────────────────────────────┐  │
│   │                    Go + Chi Router                       │  │
│   ├─────────────────────────────────────────────────────────┤  │
│   │  Middleware:                                             │  │
│   │  • CORS           • Rate Limiting                        │  │
│   │  • JWT Auth       • Request Logging                      │  │
│   │  • Error Handler  • Request ID                           │  │
│   └─────────────────────────────────────────────────────────┘  │
│                                                                 │
└────────────────────────┬────────────────────────────────────────┘
                         │
┌────────────────────────┼────────────────────────────────────────┐
│                        ▼                                        │
│                 APPLICATION LAYER                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌─────────────┐  ┌─────────────┐  ┌─────────────┐            │
│   │  Handlers   │  │  Services   │  │ Repositories│            │
│   │             │  │             │  │             │            │
│   │ • Auth      │──│ • Auth      │──│ • User      │            │
│   │ • Shipment  │  │ • Shipment  │  │ • Shipment  │            │
│   │ • Checkpoint│  │ • Geo       │  │ • Checkpoint│            │
│   │ • Leg       │  │             │  │ • Leg       │            │
│   │ • Geo       │  │             │  │             │            │
│   └─────────────┘  └─────────────┘  └──────┬──────┘            │
│                                            │                    │
└────────────────────────────────────────────┼────────────────────┘
                                             │
┌────────────────────────────────────────────┼────────────────────┐
│                                            ▼                    │
│                      DATA LAYER                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌─────────────────────────────────────────────────────────┐  │
│   │                    PostgreSQL                            │  │
│   ├─────────────────────────────────────────────────────────┤  │
│   │  Tables:                                                 │  │
│   │  • users          • checkpoints                          │  │
│   │  • shipments      • legs                                 │  │
│   └─────────────────────────────────────────────────────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
                         │
┌────────────────────────┼────────────────────────────────────────┐
│                        ▼                                        │
│                 EXTERNAL SERVICES                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   ┌─────────────┐  ┌─────────────┐  ┌─────────────┐            │
│   │  Nominatim  │  │ OpenRoute   │  │ OpenStreet  │            │
│   │  (Geocoding)│  │ Service     │  │ Map Tiles   │            │
│   │             │  │ (Routing)   │  │             │            │
│   └─────────────┘  └─────────────┘  └─────────────┘            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Backend Layer Structure

```
┌─────────────────────────────────────────────────────────────────┐
│                      REQUEST FLOW                               │
└─────────────────────────────────────────────────────────────────┘

  HTTP Request
       │
       ▼
┌─────────────────┐
│    HANDLER      │  • Parse HTTP request
│                 │  • Validate input
│                 │  • Call service
│                 │  • Format response
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│    SERVICE      │  • Business logic
│                 │  • Validation rules
│                 │  • Orchestration
│                 │  • Error handling
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   REPOSITORY    │  • Database queries
│                 │  • Data mapping
│                 │  • Transaction handling
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│    DATABASE     │  • PostgreSQL
│                 │  • Data persistence
└─────────────────┘
```

---

## 6. Database Design

### Entity Relationship Diagram

```
┌─────────────────┐       ┌─────────────────────┐
│     users       │       │     shipments       │
├─────────────────┤       ├─────────────────────┤
│ id (PK)         │       │ id (PK)             │
│ email           │◄──┐   │ title               │
│ password_hash   │   │   │ description         │
│ name            │   │   │ origin_address      │
│ phone           │   │   │ origin_lat          │
│ role            │   │   │ origin_lng          │
│ created_at      │   │   │ dest_address        │
│ updated_at      │   │   │ dest_lat            │
└─────────────────┘   │   │ dest_lng            │
                      │   │ status              │
                      └───│ created_by (FK)     │
                          │ created_at          │
                          │ updated_at          │
                          └──────────┬──────────┘
                                     │
                                     │ 1:N
                                     ▼
                          ┌─────────────────────┐
                          │    checkpoints      │
                          ├─────────────────────┤
                          │ id (PK)             │
                          │ shipment_id (FK)    │◄────┐
                          │ sequence_order      │     │
                          │ address             │     │
                          │ lat                 │     │
                          │ lng                 │     │
                          │ type                │     │
                          │ created_at          │     │
                          └──────────┬──────────┘     │
                                     │                │
                                     │                │
                                     ▼                │
                          ┌─────────────────────┐     │
                          │       legs          │     │
                          ├─────────────────────┤     │
                          │ id (PK)             │     │
                          │ shipment_id (FK)    │─────┘
                          │ from_checkpoint (FK)│
                          │ to_checkpoint (FK)  │
┌─────────────────┐       │ driver_id (FK)      │
│     users       │◄──────│ status              │
│   (drivers)     │       │ started_at          │
└─────────────────┘       │ completed_at        │
                          │ created_at          │
                          └─────────────────────┘
```

### Table Definitions

#### users
```sql
CREATE TABLE users (
    id              SERIAL PRIMARY KEY,
    email           VARCHAR(255) NOT NULL UNIQUE,
    password_hash   VARCHAR(255) NOT NULL,
    name            VARCHAR(255) NOT NULL,
    phone           VARCHAR(20),
    role            VARCHAR(20) NOT NULL DEFAULT 'driver',  -- 'admin' or 'driver'
    created_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_role ON users(role);
```

#### shipments
```sql
CREATE TABLE shipments (
    id              SERIAL PRIMARY KEY,
    title           VARCHAR(255) NOT NULL,
    description     TEXT,
    origin_address  VARCHAR(500) NOT NULL,
    origin_lat      DECIMAL(10, 8) NOT NULL,
    origin_lng      DECIMAL(11, 8) NOT NULL,
    dest_address    VARCHAR(500) NOT NULL,
    dest_lat        DECIMAL(10, 8) NOT NULL,
    dest_lng        DECIMAL(11, 8) NOT NULL,
    status          VARCHAR(20) NOT NULL DEFAULT 'draft',
    created_by      INTEGER REFERENCES users(id),
    created_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Status values: 'draft', 'planned', 'in_progress', 'completed', 'cancelled'

-- Indexes
CREATE INDEX idx_shipments_status ON shipments(status);
CREATE INDEX idx_shipments_created_by ON shipments(created_by);
```

#### checkpoints
```sql
CREATE TABLE checkpoints (
    id              SERIAL PRIMARY KEY,
    shipment_id     INTEGER NOT NULL REFERENCES shipments(id) ON DELETE CASCADE,
    sequence_order  INTEGER NOT NULL,
    address         VARCHAR(500) NOT NULL,
    lat             DECIMAL(10, 8) NOT NULL,
    lng             DECIMAL(11, 8) NOT NULL,
    type            VARCHAR(20) NOT NULL,  -- 'origin', 'checkpoint', 'destination'
    created_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    UNIQUE(shipment_id, sequence_order)
);

-- Indexes
CREATE INDEX idx_checkpoints_shipment ON checkpoints(shipment_id);
```

#### legs
```sql
CREATE TABLE legs (
    id                  SERIAL PRIMARY KEY,
    shipment_id         INTEGER NOT NULL REFERENCES shipments(id) ON DELETE CASCADE,
    from_checkpoint_id  INTEGER NOT NULL REFERENCES checkpoints(id),
    to_checkpoint_id    INTEGER NOT NULL REFERENCES checkpoints(id),
    driver_id           INTEGER REFERENCES users(id),
    status              VARCHAR(20) NOT NULL DEFAULT 'pending',
    started_at          TIMESTAMP,
    completed_at        TIMESTAMP,
    created_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at          TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Status values: 'pending', 'assigned', 'in_transit', 'completed'

-- Indexes
CREATE INDEX idx_legs_shipment ON legs(shipment_id);
CREATE INDEX idx_legs_driver ON legs(driver_id);
CREATE INDEX idx_legs_status ON legs(status);
```

### Status State Machines

#### Shipment Status
```
    ┌───────┐
    │ draft │
    └───┬───┘
        │ (all checkpoints added, drivers assigned)
        ▼
    ┌─────────┐
    │ planned │
    └────┬────┘
         │ (first leg started)
         ▼
    ┌─────────────┐
    │ in_progress │
    └──────┬──────┘
           │ (all legs completed)
           ▼
    ┌───────────┐
    │ completed │
    └───────────┘
    
    (can be cancelled from any state except completed)
```

#### Leg Status
```
    ┌─────────┐
    │ pending │  (created, no driver)
    └────┬────┘
         │ (driver assigned)
         ▼
    ┌──────────┐
    │ assigned │  (driver assigned, waiting)
    └────┬─────┘
         │ (driver clicks "Start")
         ▼
    ┌────────────┐
    │ in_transit │  (driver on the road)
    └─────┬──────┘
          │ (driver clicks "Complete")
          ▼
    ┌───────────┐
    │ completed │  (handoff done)
    └───────────┘
```

---

## 7. API Specification

### Base URL
```
Development: http://localhost:8080/api
Production:  https://api.truckrelay.com/api
```

### Authentication

All endpoints except `/auth/*` require JWT token in header:
```
Authorization: Bearer <token>
```

### Response Format

**Success Response:**
```json
{
    "success": true,
    "data": { ... }
}
```

**Error Response:**
```json
{
    "success": false,
    "error": {
        "code": "VALIDATION_ERROR",
        "message": "Invalid input",
        "details": { ... }
    }
}
```

### Endpoints

#### Authentication

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/auth/register` | Register new user |
| POST | `/auth/login` | Login and get token |
| GET | `/auth/me` | Get current user |

**POST /auth/register**
```json
// Request
{
    "email": "driver@example.com",
    "password": "securepassword",
    "name": "John Doe",
    "phone": "+1234567890",
    "role": "driver"
}

// Response
{
    "success": true,
    "data": {
        "user": {
            "id": 1,
            "email": "driver@example.com",
            "name": "John Doe",
            "role": "driver"
        },
        "token": "eyJhbGciOiJIUzI1NiIs..."
    }
}
```

**POST /auth/login**
```json
// Request
{
    "email": "driver@example.com",
    "password": "securepassword"
}

// Response
{
    "success": true,
    "data": {
        "user": { ... },
        "token": "eyJhbGciOiJIUzI1NiIs..."
    }
}
```

---

#### Users (Admin only)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/users` | List all users |
| GET | `/users/:id` | Get user by ID |
| GET | `/users/drivers` | List drivers only |

**GET /users/drivers**
```json
// Response
{
    "success": true,
    "data": {
        "drivers": [
            {
                "id": 2,
                "name": "John Doe",
                "email": "john@example.com",
                "phone": "+1234567890",
                "active_legs": 1
            }
        ]
    }
}
```

---

#### Shipments

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/shipments` | List shipments |
| POST | `/shipments` | Create shipment |
| GET | `/shipments/:id` | Get shipment details |
| PUT | `/shipments/:id` | Update shipment |
| DELETE | `/shipments/:id` | Delete shipment |
| PATCH | `/shipments/:id/status` | Update status |

**POST /shipments**
```json
// Request
{
    "title": "Electronics Shipment #001",
    "description": "500 units of electronics",
    "origin": {
        "address": "123 Main St, Dallas, TX",
        "lat": 32.7767,
        "lng": -96.7970
    },
    "destination": {
        "address": "456 Commerce St, Bentonville, AR",
        "lat": 36.3729,
        "lng": -94.2088
    }
}

// Response
{
    "success": true,
    "data": {
        "shipment": {
            "id": 1,
            "title": "Electronics Shipment #001",
            "status": "draft",
            "origin_address": "123 Main St, Dallas, TX",
            "origin_lat": 32.7767,
            "origin_lng": -96.7970,
            "dest_address": "456 Commerce St, Bentonville, AR",
            "dest_lat": 36.3729,
            "dest_lng": -94.2088,
            "checkpoints": [],
            "legs": []
        }
    }
}
```

**GET /shipments/:id**
```json
// Response
{
    "success": true,
    "data": {
        "shipment": {
            "id": 1,
            "title": "Electronics Shipment #001",
            "status": "in_progress",
            "origin_address": "123 Main St, Dallas, TX",
            "dest_address": "456 Commerce St, Bentonville, AR",
            "checkpoints": [
                {
                    "id": 1,
                    "sequence_order": 0,
                    "address": "123 Main St, Dallas, TX",
                    "type": "origin"
                },
                {
                    "id": 2,
                    "sequence_order": 1,
                    "address": "789 Highway, Austin, TX",
                    "type": "checkpoint"
                },
                {
                    "id": 3,
                    "sequence_order": 2,
                    "address": "456 Commerce St, Bentonville, AR",
                    "type": "destination"
                }
            ],
            "legs": [
                {
                    "id": 1,
                    "from_checkpoint": { "id": 1, "address": "Dallas" },
                    "to_checkpoint": { "id": 2, "address": "Austin" },
                    "driver": { "id": 2, "name": "John Doe" },
                    "status": "completed"
                },
                {
                    "id": 2,
                    "from_checkpoint": { "id": 2, "address": "Austin" },
                    "to_checkpoint": { "id": 3, "address": "Bentonville" },
                    "driver": { "id": 3, "name": "Jane Smith" },
                    "status": "in_transit"
                }
            ]
        }
    }
}
```

---

#### Checkpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/shipments/:id/checkpoints` | Add checkpoint |
| PUT | `/checkpoints/:id` | Update checkpoint |
| DELETE | `/checkpoints/:id` | Remove checkpoint |
| POST | `/shipments/:id/checkpoints/reorder` | Reorder checkpoints |

**POST /shipments/:id/checkpoints**
```json
// Request
{
    "address": "789 Highway, Austin, TX",
    "lat": 30.2672,
    "lng": -97.7431,
    "sequence_order": 1
}

// Response
{
    "success": true,
    "data": {
        "checkpoint": {
            "id": 2,
            "shipment_id": 1,
            "sequence_order": 1,
            "address": "789 Highway, Austin, TX",
            "lat": 30.2672,
            "lng": -97.7431,
            "type": "checkpoint"
        }
    }
}
```

---

#### Legs

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/legs/my-tasks` | Get driver's assigned legs |
| POST | `/shipments/:id/legs` | Create leg |
| PUT | `/legs/:id` | Update leg |
| PATCH | `/legs/:id/assign` | Assign driver |
| PATCH | `/legs/:id/start` | Start leg (driver) |
| PATCH | `/legs/:id/complete` | Complete leg (driver) |

**GET /legs/my-tasks**
```json
// Response (for logged-in driver)
{
    "success": true,
    "data": {
        "tasks": [
            {
                "id": 1,
                "shipment": {
                    "id": 1,
                    "title": "Electronics Shipment #001"
                },
                "from_checkpoint": {
                    "address": "123 Main St, Dallas, TX",
                    "lat": 32.7767,
                    "lng": -96.7970
                },
                "to_checkpoint": {
                    "address": "789 Highway, Austin, TX",
                    "lat": 30.2672,
                    "lng": -97.7431
                },
                "status": "assigned",
                "exchange_driver": {
                    "name": "Jane Smith",
                    "phone": "+1987654321"
                }
            }
        ]
    }
}
```

**PATCH /legs/:id/start**
```json
// Response
{
    "success": true,
    "data": {
        "leg": {
            "id": 1,
            "status": "in_transit",
            "started_at": "2025-01-15T10:30:00Z"
        }
    }
}
```

---

#### Geocoding & Routing

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/geo/search` | Search for address |
| GET | `/geo/route` | Get route between points |

**GET /geo/search?q=Dallas,TX**
```json
// Response
{
    "success": true,
    "data": {
        "results": [
            {
                "display_name": "Dallas, Dallas County, Texas, USA",
                "lat": 32.7767,
                "lng": -96.7970
            }
        ]
    }
}
```

**GET /geo/route?points=32.7767,-96.7970;30.2672,-97.7431;36.3729,-94.2088**
```json
// Response
{
    "success": true,
    "data": {
        "route": {
            "distance_km": 520.5,
            "duration_hours": 5.2,
            "geometry": "encoded_polyline_string..."
        }
    }
}
```

---

## 8. Frontend Structure

### Project Structure

```
truck-relay-web/
├── public/
│   └── favicon.ico
│
├── src/
│   ├── api/                          # API client layer
│   │   ├── client.ts                 # Axios instance with interceptors
│   │   ├── auth.ts                   # Auth API calls
│   │   ├── shipments.ts              # Shipment API calls
│   │   ├── checkpoints.ts            # Checkpoint API calls
│   │   ├── legs.ts                   # Leg API calls
│   │   └── geo.ts                    # Geocoding API calls
│   │
│   ├── components/                   # Reusable components
│   │   ├── ui/                       # shadcn/ui components
│   │   │   ├── button.tsx
│   │   │   ├── input.tsx
│   │   │   ├── card.tsx
│   │   │   ├── dialog.tsx
│   │   │   ├── select.tsx
│   │   │   └── ...
│   │   │
│   │   ├── layout/                   # Layout components
│   │   │   ├── Navbar.tsx
│   │   │   ├── Sidebar.tsx
│   │   │   ├── PageHeader.tsx
│   │   │   └── MainLayout.tsx
│   │   │
│   │   ├── map/                      # Map components
│   │   │   ├── RouteMap.tsx          # Main map with route display
│   │   │   ├── CheckpointMarker.tsx  # Custom checkpoint markers
│   │   │   ├── AddressSearch.tsx     # Location search input
│   │   │   └── RoutePolyline.tsx     # Route line display
│   │   │
│   │   ├── shipment/                 # Shipment components
│   │   │   ├── ShipmentCard.tsx      # Shipment summary card
│   │   │   ├── ShipmentForm.tsx      # Create/edit form
│   │   │   ├── ShipmentStatus.tsx    # Status badge
│   │   │   ├── CheckpointList.tsx    # List of checkpoints
│   │   │   └── LegTimeline.tsx       # Visual leg progress
│   │   │
│   │   ├── driver/                   # Driver-specific components
│   │   │   ├── TaskCard.tsx          # Driver task card
│   │   │   ├── TaskDetail.tsx        # Full task view
│   │   │   └── ExchangeInfo.tsx      # Driver exchange details
│   │   │
│   │   └── common/                   # Common/shared components
│   │       ├── LoadingSpinner.tsx
│   │       ├── ErrorMessage.tsx
│   │       ├── ConfirmDialog.tsx
│   │       └── EmptyState.tsx
│   │
│   ├── pages/                        # Page components
│   │   ├── auth/
│   │   │   ├── Login.tsx
│   │   │   └── Register.tsx
│   │   │
│   │   ├── admin/                    # Admin pages
│   │   │   ├── Dashboard.tsx         # Admin dashboard
│   │   │   ├── Shipments.tsx         # Shipments list
│   │   │   ├── ShipmentDetail.tsx    # Single shipment view
│   │   │   ├── CreateShipment.tsx    # New shipment wizard
│   │   │   └── Drivers.tsx           # Driver management
│   │   │
│   │   └── driver/                   # Driver pages
│   │       ├── MyTasks.tsx           # Driver's tasks
│   │       └── TaskDetail.tsx        # Task execution
│   │
│   ├── hooks/                        # Custom hooks
│   │   ├── useAuth.ts                # Auth state & actions
│   │   ├── useShipments.ts           # Shipments data
│   │   ├── useTasks.ts               # Driver tasks
│   │   └── useGeocoding.ts           # Location search
│   │
│   ├── context/                      # React context
│   │   ├── AuthContext.tsx           # Auth provider
│   │   └── ToastContext.tsx          # Notifications
│   │
│   ├── types/                        # TypeScript types
│   │   ├── index.ts                  # Barrel export
│   │   ├── auth.ts                   # Auth types
│   │   ├── shipment.ts               # Shipment types
│   │   ├── checkpoint.ts             # Checkpoint types
│   │   └── leg.ts                    # Leg types
│   │
│   ├── utils/                        # Utility functions
│   │   ├── format.ts                 # Formatting helpers
│   │   ├── validation.ts             # Form validation
│   │   └── constants.ts              # App constants
│   │
│   ├── App.tsx                       # Root component
│   ├── main.tsx                      # Entry point
│   └── index.css                     # Global styles
│
├── index.html
├── tailwind.config.js
├── tsconfig.json
├── vite.config.ts
└── package.json
```

### Key Components

#### RouteMap.tsx
```
┌─────────────────────────────────────────────────────────────┐
│                        Route Map                             │
├─────────────────────────────────────────────────────────────┤
│ ┌─────────────────────────────────────────────────────────┐ │
│ │                                                         │ │
│ │    [Leaflet Map with OpenStreetMap tiles]              │ │
│ │                                                         │ │
│ │         ● Origin (Dallas)                              │ │
│ │          \                                              │ │
│ │           ◆ Checkpoint 1 (Austin)                      │ │
│ │            \                                            │ │
│ │             ◆ Checkpoint 2 (Fayetteville)              │ │
│ │              \                                          │ │
│ │               ● Destination (Bentonville)              │ │
│ │                                                         │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                              │
│ Props:                                                       │
│ - checkpoints: Checkpoint[]                                  │
│ - route?: RouteGeometry                                      │
│ - onMapClick?: (lat, lng) => void                           │
│ - editable?: boolean                                         │
└─────────────────────────────────────────────────────────────┘
```

#### ShipmentForm.tsx (Wizard Steps)
```
┌─────────────────────────────────────────────────────────────┐
│                    Create Shipment                           │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Step: [1]━━━━[2]━━━━[3]━━━━[4]                             │
│        Basic  Route  Assign  Review                          │
│                                                              │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ Step 1: Basic Info                                      │ │
│ │                                                         │ │
│ │ Title: [________________________]                       │ │
│ │                                                         │ │
│ │ Origin: [Dallas, TX____________] 🔍                     │ │
│ │                                                         │ │
│ │ Destination: [Bentonville, AR___] 🔍                    │ │
│ │                                                         │ │
│ │                            [Next →]                     │ │
│ └─────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

### Page Layouts

#### Admin Dashboard
```
┌─────────────────────────────────────────────────────────────┐
│ ┌─────────┐ TruckRelay          [John Doe ▼] [Logout]       │
│ │  LOGO   │                                                  │
├─┴─────────┴─────────────────────────────────────────────────┤
│ │         │                                                  │
│ │ Dashboard│  Dashboard                                      │
│ │ Shipments│  ─────────────────────────────────             │
│ │ Drivers  │                                                 │
│ │          │  ┌─────────┐ ┌─────────┐ ┌─────────┐          │
│ │          │  │ Active  │ │In Transit│ │Completed│          │
│ │          │  │   12    │ │    5    │ │   47    │          │
│ │          │  └─────────┘ └─────────┘ └─────────┘          │
│ │          │                                                 │
│ │          │  Recent Shipments                               │
│ │          │  ┌───────────────────────────────────────┐     │
│ │          │  │ #001 Dallas → Bentonville  [Progress] │     │
│ │          │  │ #002 Houston → Memphis     [Progress] │     │
│ │          │  │ #003 Austin → Nashville    [Progress] │     │
│ │          │  └───────────────────────────────────────┘     │
│ │          │                                                 │
└─┴──────────┴─────────────────────────────────────────────────┘
```

#### Driver Tasks Page
```
┌─────────────────────────────────────────────────────────────┐
│ ┌─────────┐ TruckRelay          [Jane Smith ▼] [Logout]     │
│ │  LOGO   │                                                  │
├─┴─────────┴─────────────────────────────────────────────────┤
│                                                              │
│  My Tasks                           Today: Jan 15, 2025      │
│  ─────────────────────────────────────────────────────────  │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐ │
│  │ ⚡ ACTIVE                                               │ │
│  │ ┌────────────────────────────────────────────────────┐ │ │
│  │ │ Shipment #001                                      │ │ │
│  │ │ Dallas → Austin                                    │ │ │
│  │ │ Status: In Transit                                 │ │ │
│  │ │ Meet: John Doe at Austin Relay Point              │ │ │
│  │ │                               [View Details →]     │ │ │
│  │ └────────────────────────────────────────────────────┘ │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐ │
│  │ 📋 UPCOMING                                            │ │
│  │ ┌────────────────────────────────────────────────────┐ │ │
│  │ │ Shipment #004                                      │ │ │
│  │ │ Dallas → Waco                                      │ │ │
│  │ │ Scheduled: Tomorrow 8:00 AM                        │ │ │
│  │ └────────────────────────────────────────────────────┘ │ │
│  └────────────────────────────────────────────────────────┘ │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## 9. Guardian System

### Overview

Guardian is a two-part code quality system:

```
┌─────────────────────────────────────────────────────────────────┐
│                         GUARDIAN                                 │
├─────────────────────────────┬───────────────────────────────────┤
│     PART 1: Pre-commit      │     PART 2: Functionality         │
│     (Code Quality)          │     (Architecture Guards)         │
├─────────────────────────────┼───────────────────────────────────┤
│ • go fmt                    │ • Layer dependency checks         │
│ • go vet                    │ • Model validation                │
│ • staticcheck               │ • API contract validation         │
│ • golangci-lint             │ • Context usage                   │
│ • File size limits (800)    │ • Error wrapping patterns         │
│ • Function size limits (250)│ • TruckRelay domain rules         │
│ • Error handling patterns   │ • Security checks                 │
│ • Naming conventions        │ • Test coverage                   │
└─────────────────────────────┴───────────────────────────────────┘
```

### Rules Enforced

| Rule | Limit | Rationale |
|------|-------|-----------|
| Max file lines | 800 | Keeps files focused |
| Max function lines | 250 | Encourages modularity |
| Min test coverage | 60% | Ensures quality |
| Error handling | Required | No ignored errors |
| Context usage | Required | First param in services |

### Guardian Files

```
truck-relay-api/
├── scripts/
│   ├── guardian.sh           # Main script
│   └── setup-guardian.sh     # Setup script
├── guardian/
│   ├── config.json           # Configuration
│   ├── README.md             # Documentation
│   └── rules/
│       ├── architecture_guard.sh
│       └── custom_rules.sh
├── .githooks/
│   └── pre-commit
└── .golangci.yml
```

### Usage

```bash
# Setup (one time)
./scripts/setup-guardian.sh

# Run all checks
./scripts/guardian.sh

# Pre-commit only
./scripts/guardian.sh --pre-commit

# Full with tests
./scripts/guardian.sh --full

# Auto-fix
./scripts/guardian.sh --fix
```

---

## 10. Development Phases

### Phase 1: Foundation + Guardian (Week 1)

```
Week 1: Foundation
├── Day 1-2: Guardian System ✓
│   ├── [✓] guardian.sh main script
│   ├── [✓] architecture_guard.sh
│   ├── [✓] Pre-commit hooks
│   ├── [✓] golangci-lint config
│   └── [✓] Setup script
│
├── Day 3-4: Go Backend Setup
│   ├── [ ] Initialize go.mod
│   ├── [ ] Create folder structure
│   │   ├── cmd/api/main.go
│   │   ├── internal/config/
│   │   ├── internal/model/
│   │   ├── internal/repository/
│   │   ├── internal/service/
│   │   ├── internal/handler/
│   │   └── internal/middleware/
│   ├── [ ] Config loading (env vars)
│   └── [ ] Database connection
│
├── Day 5: Database Migrations
│   ├── [ ] Install golang-migrate
│   ├── [ ] Create migrations
│   │   ├── 001_create_users
│   │   ├── 002_create_shipments
│   │   ├── 003_create_checkpoints
│   │   └── 004_create_legs
│   └── [ ] Migration scripts
│
├── Day 6-7: Authentication
│   ├── [ ] User model
│   ├── [ ] User repository
│   ├── [ ] Auth service (register, login)
│   ├── [ ] Auth handler
│   ├── [ ] JWT middleware
│   ├── [ ] Password hashing (bcrypt)
│   └── [ ] Auth tests
│
└── Deliverables:
    • Working Go server
    • Database with migrations
    • Register/Login endpoints
    • JWT authentication
    • Guardian running on commits
```

### Phase 2: Core CRUD (Week 2)

```
Week 2: Shipments & Checkpoints
├── Day 1-2: Shipment CRUD
│   ├── [ ] Shipment model
│   ├── [ ] Shipment repository
│   │   ├── Create
│   │   ├── GetByID
│   │   ├── List (with filters)
│   │   ├── Update
│   │   └── Delete
│   ├── [ ] Shipment service
│   │   ├── Business validation
│   │   └── Status management
│   ├── [ ] Shipment handler
│   └── [ ] Shipment tests
│
├── Day 3-4: Checkpoint CRUD
│   ├── [ ] Checkpoint model
│   ├── [ ] Checkpoint repository
│   ├── [ ] Checkpoint service
│   │   ├── Sequence management
│   │   └── Auto-create origin/dest
│   ├── [ ] Checkpoint handler
│   └── [ ] Checkpoint tests
│
├── Day 5-6: Leg CRUD
│   ├── [ ] Leg model
│   ├── [ ] Leg repository
│   ├── [ ] Leg service
│   │   ├── Auto-create from checkpoints
│   │   ├── Driver assignment
│   │   └── Status transitions
│   ├── [ ] Leg handler
│   └── [ ] Leg tests
│
├── Day 7: Integration
│   ├── [ ] Wire all components
│   ├── [ ] Integration tests
│   └── [ ] API documentation
│
└── Deliverables:
    • Full Shipment CRUD API
    • Checkpoint management
    • Leg creation and assignment
    • All tests passing
    • Guardian checks passing
```

### Phase 3: Frontend Foundation (Week 3)

```
Week 3: React Setup & Auth
├── Day 1-2: Project Setup
│   ├── [ ] Create Vite + React + TS project
│   ├── [ ] Install dependencies
│   │   ├── react-router-dom
│   │   ├── axios
│   │   ├── tailwindcss
│   │   ├── shadcn/ui
│   │   └── leaflet + react-leaflet
│   ├── [ ] Configure Tailwind
│   ├── [ ] Setup folder structure
│   └── [ ] Configure API client
│
├── Day 3-4: Authentication UI
│   ├── [ ] AuthContext
│   ├── [ ] Login page
│   ├── [ ] Register page
│   ├── [ ] Protected routes
│   ├── [ ] Navbar with user menu
│   └── [ ] Token storage
│
├── Day 5-6: Layout & Navigation
│   ├── [ ] Main layout component
│   ├── [ ] Sidebar navigation
│   ├── [ ] Page header component
│   ├── [ ] Admin routes
│   └── [ ] Driver routes
│
├── Day 7: Basic Pages
│   ├── [ ] Admin dashboard (placeholder)
│   ├── [ ] Shipments list page
│   ├── [ ] Driver tasks page
│   └── [ ] 404 page
│
└── Deliverables:
    • Working React app
    • Login/Register working
    • Role-based routing
    • Basic page structure
```

### Phase 4: Maps Integration (Week 4)

```
Week 4: Maps & Geocoding
├── Day 1-2: Backend Geo Services
│   ├── [ ] Nominatim proxy endpoint
│   │   └── /api/geo/search
│   ├── [ ] OpenRouteService proxy
│   │   └── /api/geo/route
│   ├── [ ] Rate limiting
│   └── [ ] Response caching
│
├── Day 3-4: Map Components
│   ├── [ ] RouteMap component
│   │   ├── Leaflet setup
│   │   ├── OpenStreetMap tiles
│   │   └── Route polyline
│   ├── [ ] CheckpointMarker
│   │   ├── Origin marker (green)
│   │   ├── Checkpoint marker (blue)
│   │   └── Destination marker (red)
│   ├── [ ] AddressSearch component
│   │   └── Autocomplete with Nominatim
│   └── [ ] Click-to-add checkpoint
│
├── Day 5-6: Create Shipment Wizard
│   ├── [ ] Step 1: Basic info + addresses
│   ├── [ ] Step 2: Map view + checkpoints
│   ├── [ ] Step 3: Assign drivers
│   ├── [ ] Step 4: Review & create
│   └── [ ] Form validation
│
├── Day 7: Shipment Detail Page
│   ├── [ ] Map with full route
│   ├── [ ] Checkpoint list
│   ├── [ ] Leg status timeline
│   └── [ ] Edit capabilities
│
└── Deliverables:
    • Interactive maps
    • Address search working
    • Route visualization
    • Create shipment wizard
    • Shipment detail view
```

### Phase 5: Driver Experience (Week 5)

```
Week 5: Driver Features
├── Day 1-2: Driver API
│   ├── [ ] GET /legs/my-tasks endpoint
│   ├── [ ] PATCH /legs/:id/start
│   ├── [ ] PATCH /legs/:id/complete
│   └── [ ] Exchange driver info
│
├── Day 3-4: Driver Dashboard
│   ├── [ ] Tasks list page
│   │   ├── Active tasks
│   │   ├── Upcoming tasks
│   │   └── Completed tasks
│   ├── [ ] Task card component
│   └── [ ] Status badges
│
├── Day 5-6: Task Detail Page
│   ├── [ ] Full task information
│   ├── [ ] Map with route
│   ├── [ ] Exchange driver info
│   │   ├── Name
│   │   ├── Phone (click to call)
│   │   └── Vehicle info
│   ├── [ ] Start trip button
│   └── [ ] Complete & handoff button
│
├── Day 7: Status Flow
│   ├── [ ] Status update animations
│   ├── [ ] Confirmation dialogs
│   └── [ ] Success notifications
│
└── Deliverables:
    • Driver can see tasks
    • Driver can start/complete legs
    • Exchange info visible
    • Full task lifecycle working
```

### Phase 6: Polish & Deploy (Week 6)

```
Week 6: Polish & Deployment
├── Day 1-2: Real-time Updates
│   ├── [ ] Polling for status updates
│   │   └── Or WebSocket if time permits
│   ├── [ ] Auto-refresh shipment status
│   └── [ ] Toast notifications
│
├── Day 3-4: UI Polish
│   ├── [ ] Loading states
│   ├── [ ] Error handling UI
│   ├── [ ] Empty states
│   ├── [ ] Mobile responsiveness
│   └── [ ] Animations/transitions
│
├── Day 5: Testing
│   ├── [ ] Backend integration tests
│   ├── [ ] Frontend component tests
│   └── [ ] End-to-end happy path
│
├── Day 6-7: Deployment
│   ├── [ ] Docker setup
│   │   ├── Dockerfile for API
│   │   ├── docker-compose.yml
│   │   └── Nginx for frontend
│   ├── [ ] Environment configs
│   ├── [ ] Database setup
│   └── [ ] Deploy to cloud
│       └── (DigitalOcean, Railway, or Render)
│
└── Deliverables:
    • Polished UI/UX
    • Real-time updates
    • Deployed prototype
    • Demo-ready application
```

### Phase Summary Timeline

```
┌────────────────────────────────────────────────────────────────┐
│                    6-WEEK TIMELINE                              │
├────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Week 1        Week 2        Week 3        Week 4              │
│  ────────      ────────      ────────      ────────            │
│  Foundation    Core CRUD     Frontend      Maps                 │
│  + Guardian    Backend       Foundation    Integration          │
│                                                                 │
│  ████████      ████████      ████████      ████████            │
│  Go setup      Shipments     React setup   Geo services        │
│  Database      Checkpoints   Auth UI       Map components      │
│  Auth API      Legs          Routing       Create wizard       │
│                                                                 │
│  Week 5        Week 6                                          │
│  ────────      ────────                                        │
│  Driver        Polish &                                        │
│  Experience    Deploy                                          │
│                                                                 │
│  ████████      ████████                                        │
│  Driver API    Real-time                                       │
│  Task pages    Testing                                         │
│  Status flow   Deployment                                      │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

---

## 11. Tech Stack & Tools

### Backend

| Category | Technology | Purpose |
|----------|------------|---------|
| Language | Go 1.21+ | Main backend language |
| Router | Chi | HTTP routing |
| Database | PostgreSQL | Data persistence |
| DB Driver | pgx | PostgreSQL driver |
| DB Queries | sqlx | Query helper |
| Migrations | golang-migrate | Schema migrations |
| Auth | JWT (golang-jwt) | Authentication |
| Password | bcrypt | Password hashing |
| Config | godotenv | Environment variables |
| Logging | slog (stdlib) | Structured logging |
| Testing | testing + testify | Unit/integration tests |

### Frontend

| Category | Technology | Purpose |
|----------|------------|---------|
| Framework | React 18 | UI framework |
| Language | TypeScript | Type safety |
| Build | Vite | Fast builds |
| Routing | react-router-dom | Navigation |
| HTTP | Axios | API calls |
| Styling | Tailwind CSS | Utility-first CSS |
| Components | shadcn/ui | UI component library |
| Maps | Leaflet | Map rendering |
| Map React | react-leaflet | React bindings |
| State | React Context | Simple state management |
| Forms | react-hook-form | Form handling |
| Validation | zod | Schema validation |

### Development

| Category | Technology | Purpose |
|----------|------------|---------|
| Version Control | Git | Source control |
| Code Quality | Guardian | Custom quality system |
| Linting | golangci-lint | Go linting |
| Formatting | gofmt | Go formatting |
| Static Analysis | staticcheck | Go analysis |

### Deployment (Optional)

| Category | Technology | Purpose |
|----------|------------|---------|
| Containers | Docker | Containerization |
| Orchestration | docker-compose | Local multi-container |
| Hosting | Railway / Render | Cloud deployment |
| Database | Supabase / Neon | Managed PostgreSQL |

---

## 12. Free APIs & Services

### Geocoding - Nominatim (OpenStreetMap)

```
Base URL: https://nominatim.openstreetmap.org

# Search for address
GET /search?q=Dallas,TX&format=json

# Reverse geocode
GET /reverse?lat=32.7767&lon=-96.7970&format=json

Limits:
- 1 request per second
- No API key needed
- Must include User-Agent header
```

### Routing - OpenRouteService

```
Base URL: https://api.openrouteservice.org

# Get route
GET /v2/directions/driving-car?
    api_key=YOUR_KEY&
    start=-96.7970,32.7767&
    end=-94.2088,36.3729

Limits:
- 2,000 requests/day (free tier)
- Requires free API key
- Sign up: https://openrouteservice.org/dev
```

### Map Tiles - OpenStreetMap

```
Tile URL: https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png

# Usage in Leaflet:
L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
    attribution: '© OpenStreetMap contributors'
})

Limits:
- Heavy usage policy
- Must include attribution
- No API key needed
```

### Cost Summary

| Service | Cost | Notes |
|---------|------|-------|
| Nominatim | Free | Respect rate limits |
| OpenRouteService | Free | 2000 req/day |
| OpenStreetMap Tiles | Free | Attribution required |
| PostgreSQL (local) | Free | Development |
| Supabase (hosted) | Free tier | 500MB database |

---

## 13. Environment Setup

### Backend (.env)

```env
# Server
PORT=8080
ENV=development

# Database
DATABASE_URL=postgres://postgres:password@localhost:5432/truckrelay?sslmode=disable

# JWT
JWT_SECRET=your-super-secret-jwt-key-change-in-production
JWT_EXPIRY=24h

# External APIs
ORS_API_KEY=your-openrouteservice-api-key

# Rate Limiting
NOMINATIM_RATE_LIMIT=1  # requests per second
```

### Frontend (.env)

```env
VITE_API_URL=http://localhost:8080/api
VITE_MAP_TILE_URL=https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png
```

### Database Setup

```bash
# Create database
createdb truckrelay

# Run migrations
migrate -path migrations -database "$DATABASE_URL" up

# Rollback migrations
migrate -path migrations -database "$DATABASE_URL" down

# Create new migration
migrate create -ext sql -dir migrations -seq create_users
```

### Local Development

```bash
# Terminal 1: Backend
cd truck-relay-api
go run cmd/api/main.go

# Terminal 2: Frontend
cd truck-relay-web
npm run dev

# Terminal 3: Database (if using Docker)
docker-compose up postgres
```

---

## 14. Future Enhancements

### Post-MVP Features

```
Priority 1 (Soon after MVP):
├── [ ] Mobile app (React Native)
├── [ ] Real-time tracking (WebSocket)
├── [ ] Push notifications
├── [ ] SMS notifications (Twilio)
└── [ ] Driver location updates

Priority 2 (Medium term):
├── [ ] Route optimization algorithm
├── [ ] Automatic checkpoint suggestions
├── [ ] Load matching (bidirectional)
├── [ ] Analytics dashboard
├── [ ] Reports and exports
└── [ ] Multi-language support

Priority 3 (Long term):
├── [ ] Mobile offline mode
├── [ ] Photo proof of delivery
├── [ ] Digital signatures
├── [ ] Integration with ELD devices
├── [ ] Fuel cost calculator
├── [ ] Weather-aware routing
└── [ ] Machine learning for demand prediction
```

### Scalability Considerations

```
When scaling beyond prototype:
├── API
│   ├── Add Redis for caching
│   ├── Rate limiting per user
│   └── Load balancer
│
├── Database
│   ├── Read replicas
│   ├── Connection pooling
│   └── Indexing optimization
│
├── Real-time
│   ├── WebSocket server
│   ├── Redis pub/sub
│   └── Server-sent events
│
└── Infrastructure
    ├── Kubernetes deployment
    ├── Auto-scaling
    └── Multi-region
```

---

## Appendix A: Quick Reference Commands

```bash
# Guardian
./scripts/guardian.sh              # Run all checks
./scripts/guardian.sh --pre-commit # Quick checks
./scripts/guardian.sh --fix        # Auto-fix

# Backend
go run cmd/api/main.go             # Run server
go test ./...                      # Run tests
go build -o bin/api cmd/api/main.go # Build

# Database
migrate -path migrations -database "$DATABASE_URL" up
migrate -path migrations -database "$DATABASE_URL" down 1

# Frontend
npm run dev                        # Dev server
npm run build                      # Production build
npm run preview                    # Preview build
```

---

## Appendix B: API Quick Reference

```
Auth:
  POST /api/auth/register
  POST /api/auth/login
  GET  /api/auth/me

Users:
  GET  /api/users
  GET  /api/users/:id
  GET  /api/users/drivers

Shipments:
  GET    /api/shipments
  POST   /api/shipments
  GET    /api/shipments/:id
  PUT    /api/shipments/:id
  DELETE /api/shipments/:id
  PATCH  /api/shipments/:id/status

Checkpoints:
  POST   /api/shipments/:id/checkpoints
  PUT    /api/checkpoints/:id
  DELETE /api/checkpoints/:id

Legs:
  GET   /api/legs/my-tasks
  POST  /api/shipments/:id/legs
  PATCH /api/legs/:id/assign
  PATCH /api/legs/:id/start
  PATCH /api/legs/:id/complete

Geo:
  GET /api/geo/search?q=Dallas,TX
  GET /api/geo/route?points=lat,lng;lat,lng
```

---

**Document End**

*This plan serves as the complete reference for building the TruckRelay prototype. Update as needed during development.*