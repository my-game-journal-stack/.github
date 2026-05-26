# System Requirements

This document defines the technical architecture, infrastructure/scalability requirements, and operational design for the gaming platform. The platform is designed to encourage multiplayer physical gaming sessions, minimizing hardware requirements for participants at group level.

The architecture covers:

- Client-facing frontend
- Backend services
- Scalability and load distribution
- Database replication and storage
- Monitoring and operational concerns
- Security and Authentication
- Exposed APIs

## Customer Requirements

- Minimal device with internet access.
- Web browser with HTTPS support.
- Users must own or create a gaming account.
- A minimum of one gaming-capable device is required per gaming session.

## Software Requirements

- Backend code
- Gateway code
- Frontend interface

## Scalability Requirements

CAP Theorem:

In case of a network disruption high availability is preferred. Consistency is a manner of very sensitive and important data. In our case we manage personal game libraries. Syncs between nodes can be delayed with no bad consequences on the user's experience.

- High Availability:
  - Multiple backend nodes
  - Load balancing
- Fault Tolerance:
  - Database replication
- Performance:
  - API Gateway SSL termination:
    - Backend Service doesn’t have to
  - Signed upload URLs:
    - Allow secure direct uploads
    - Reduce backend traffic
    - Minimize server-side bandwidth usage
- Cache Strategy:
  - Current architecture intentionally excludes Redis caching.
- Application responses do not yet justify dedicated caching complexity
- Simpler infrastructure management during early stages

# Architecture

##

<p id="gdcalert1" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image1.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert2">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>

![alt_text](images/image1.png "image_tooltip")
Client Interface

The frontend acts as the client-facing layer responsible for:

- User authentication
- Session management
- Game interaction and media uploading
- API consumption

## API Gateway

The API Gateway serves as the central entry point. Acts as a Load Balancer, redistributing traffic using RR algorithms. In future implementation, this model can be changed to request rerouting based on the HTTP method/verb.

Responsibilities:

- Request routing
- Authentication validation
- SSL termination
- Rate limiting:
  - DDOS mitigation support
- Monitoring:
  - Server health
  - API performance
  - Error tracking
- Metrics
  - CPU usage
  - Memory usage
  - Latency
  - Throughput
  - Logs

Enables **horizontal scaling**, easy to add one new node.

- No CDN - country wise solution
- No Redis cache - app doesn’t respond with large payloads

## Backend Service

The backend is responsible for actually handling the requests forwarded by the gateway. Its primary concerns are:

- User management
- Authentication and Authorization
- Matchmaking
- Game library and media synchronization

## Database

Scaling methods:

- Read replicas
- Query optimization
- Connection pooling

The database layer stores:

- User profiles
- Challenge history
- Game entries and media urls

Database replication:

- Improves availability
- Increases read throughput
- Provides failover support
- Reduces downtime

Replication strategy:

- Primary-write node
- Multiple read replicas
- Automated failover handling
- Designated cronjob for database sync

## Buckets

Cloud storage buckets are used for:

- Media uploads
- Replay storage
- Game assets
- Temporary session files

# Security

## API Security

- HTTPS enforcement
- Request validation
- Input sanitization
- Rate limiting

## Infrastructure Security

- Firewall policies
- IAM role management
- Private networking
- Secret management

## User Security

- Password hashing

# APIs

Our clients benefit from clearly documented REST API provided below. All system resources define the CRUD lifecycle operations. Each one is mapped to a specific HTTP verb according to:

- Create - POST
- Read - GET
- Update - PUT
- Delete - DELETE

Resource wise:

- Account/Profile Management:
  - Endpoint: /api/users
  - Methods: POST, GET, DELETE
- User Challenges:
  - Endpoint: /api/challenges
  - Methods: POST, GET, PUT, DELETE
- Game Entry:
  - Endpoint: /api/games
  - Methods: POST, GET, PUT, DELETE
- Game Media:
  - Endpoint: /api/games/{gameId}/media/{mediaUuid}
  - Method: POST, GET, PUT, DELETE
