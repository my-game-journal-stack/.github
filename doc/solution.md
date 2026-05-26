# Solution

As a solution, we created "My Game Journal", a platform where the users have their own gaming library and can manage their "Games Wishlist", "Ongoing Games" and "Completed Games" categories. The user can share their thoughts about those games and share the media of their journey through it. In addition, they can connect with other players and invite them to online or LAN gaming sessions.

## Resources

Our application has the following resources: User, Game, Media, Challenge.

### User

It represents an individual registered account on the platform. It holds the identity, preferences, and social connections of the gamer. It has a User ID, Username, Email, Password, Location and Stats. The User interacts with all the other resources as it follows:

- Game: A User has a library where they can add Games and categorise it by the state of the game (if it’s on a wishlist, it’s ongoing or it’s finished).
- Media: A User can add media to a Game, such as a screenshot or video gameplay so they can register their journey.
- Challenge: A User can invite other Users to a Challenge, either online or offline, for a certain Game (example: User A invites User B to an online session of FIFA).

### Game

It represents a specific video game title available in the application's global database given by the RAWG API. It has a Game ID, Title, Genre, Cover Image, Platforms and Price. The Game interacts only with User and Media:

- User: A Game is added to a User’s Library in order for the User to record their journey with it.
- Media: A game can have multiple Media attachments that represent the User’s journey through that specific Game.

### Media

It represents the visual proof of a User's journey (screenshots, clips, or achievement captures) uploaded to cloud storage. It has Media ID, File, Media Type (if it’s a video or an image), Timestamp and its Associated Description. Media interacts with User and Game:

- User: A Media entry is linked to an User.
- Game: A Media entry is linked to a Game.

### Challenge

It represents the invitation system between two Users. It has a Challenge ID, Host User ID, Invited User ID, Game ID, Session Type and Status. Challenge interacts with User and Game:

- User: UserA decides to use the Challenge feature to invite UserB to an online/offline game session.
- Game: When UserA invites UserB, Challenge also gives the UserB the Game Name that it was chosen by UserA.

## Technologies

The development of the game library application is centered on a Cloud-based architecture, utilizing Google Cloud components.

### Backend & Infrastructure

- **Python & FastAPI:** Chosen as the core backend framework due to its high performance, native support for asynchronous programming and automatic OpenAPI/Swagger documentation generation. This ensures fast API responses when fetching data from external gaming networks.
- **Docker:** Used to containerize the application, ensuring that the development environment matches the production environment.
- **Google Cloud Run:** A serverless platform used to deploy the Docker containers. It was chosen because it automatically scales up or down based on traffic, using the exact compute resources.
- **Google Cloud SQL:** Houses our relational database (MySQL). It provides automated backups, scaling, and high availability for storing complex user libraries, relationships, and challenge statuses.
- **Google API Gateway:** Acts as the single entry point for the frontend, handling routing, protecting backend services, and managing API traffic.
- **Google Secret Manager:** Securely stores sensitive data such as database credentials, session tokens, and external API keys, ensuring they are never hardcoded into the source code.
- **Firebase Authentication & Storage:** Firebase is utilized for quick, secure user authentication (OAuth/Email sign-in) and Firebase Storage acts as our cloud bucket to host user-uploaded screenshots and media.
- **Google Cloud Monitoring & reCAPTCHA:** Cloud Monitoring provides real-time logs and error tracking, while reCAPTCHA protects our registration and login endpoints from automated bot attacks.

### Frontend Ecosystem

- **Node.js & Vite:** Vite is used as the frontend build tool because of its Hot Module Replacement during development and optimized bundling for production.
- **JavaScript:** The core language used to build a dynamic, responsive Single Page Application (SPA) that allows smooth navigation without page reloads.

### External APIs Integration

- **RAWG API:** Used as the database to fetch up-to-date game titles, cover images, genres, and supported platforms.
- **CheapShark API:** Integrated to fetch live pricing and deals for games, adding monetization context to the user's wishlist.
- **Frankfurter API:** Since CheapShark provides prices primarily in USD, the Frankfurter API is utilized to perform real-time currency conversion into EUR and RON, providing a localized experience.

## Innovations

While standard gaming applications focus solely on data tracking, My Game Journal introduces innovation across social, application-level, and infrastructure levels.

### Social Innovation: Decentralized "Couch Play" & Physical Session Orchestration

Most modern gaming platforms focus entirely on isolated online matchmaking. The social innovation of our application lies in "couch co-op" and LAN parties. By mapping the platform’s Location metrics and the offline capabilities of the `/api/challenges` endpoint, the app allows users to host LAN parties and shared-device sessions. This shifts the focus from purely online matchmaking to real-world, centralized community gaming setups.

### Performance Innovation: Media Upload Pipeline

To support the `/api/games/{gameId}/media/{mediaUuid}` endpoint without bottlenecking backend traffic, the platform eliminates traditional server-side file handling through a hybrid approach:

- **Direct Cloud Injection:** Utilizing the Signed Upload URLs workflow specified in the Storage Architecture, the client bypasses the FastAPI backend entirely, uploading data directly to Firebase/Google Cloud Storage. This drastically reduces server-side CPU utilization and eliminates data transit costs on the main backend.

### Architectural Innovation: Unified API Gateway & Resource Aggregation

Instead of implementing a traditional, complex Load Balancer, the system utilizes a streamlined Google API Gateway as a reverse proxy and single entry point. The innovation lies in its role as a secure traffic aggregator. It enforces HTTPS, checks authentication metadata, controls rate limiting, and handles third-party data streams (RAWG, CheapShark, Frankfurter API) simultaneously. This prevents the frontend from making multiple fragmented API calls, ensuring optimal performance on low-spec client devices.

### Infrastructure Resilience: Read-Replica Dependency (No-Cache)

To maintain structural simplicity during early deployment stages, the architecture intentionally excludes a Redis caching layer. To compensate for this without sacrificing performance during traffic spikes, the platform relies on an optimized Primary-Replica database architecture via Google Cloud SQL:

- The system routes data writes (such as creating users via `/api/users` or launching challenges) strictly to the Primary node.
- All high-frequency, read-heavy operations (browsing other users' journals, searching games, or verifying stats) are dynamically offloaded to multiple Read-Replicas. This ensures high availability and low latency without the architectural overhead of an external memory cache.

## Limits

While the architecture is designed to be highly scalable in the future, the current implementation operates under several logical, functional, and physical constraints due to early-stage development and budgetary limitations:

- The application is strictly designed as a country-wide solution, rather than an international platform. It relies on localized features, such as the Frankfurter API for converting game prices specifically into RON and EUR, and location-based matchmaking tailored to regional coordinates. Because the infrastructure lacks a global Content Delivery Network (CDN) and multi-region database deployment, users accessing the app from outside the target region will experience high network latency.
- The platform explicitly does not support live video streaming or rich video hosting features. Allowing users to broadcast live gameplay or host uncompressed video clips requires immense network bandwidth, dedicated media transcoders, and high-cost video distribution infrastructure. To keep cloud costs sustainable, media features are strictly limited to static images (screenshots) and short, highly compressed clips handled asynchronously via Signed URLs.
- As a project developed under strict student budget constraints, the physical deployment layer is deliberately minimal. The application is deployed on a single server node without a dedicated external Load Balancer or an enterprise-grade global infrastructure. Consequently, the maximum throughput of the system is capped, meaning the platform can reliably handle a maximum of a few thousand concurrent requests. Exceeding this traffic threshold without scaling up the server node or adding memory caching could lead to response delays or temporary service interruptions.
