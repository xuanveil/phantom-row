# Ticket Booking: Build Plan

Follow the steps from top to bottom. A step is finished only when its "Done when" check passes and the code is committed.

**How to ask for code:** "Give me the code for step 2.3." In a new chat, attach `README.md`, this plan and your project files. Paste the full error if something fails.

**Time:** about 3 to 4 weeks with AI help at 2 to 3 hours a day. This is a rough estimate.

## Folder layout

```
ticket-booking/
├── backend/          Spring Boot, package com.sibani.booking
├── frontend/         React with Vite, JavaScript
├── .github/workflows/
├── docker-compose.yml
├── .env.example
└── README.md
```

## Phase 0: Prepare your computer

| Step | What to do | Done when |
|---|---|---|
| 0.1 | Install JDK 17, Maven, Node.js LTS, Docker, Git, an IDE and Postman | Each tool prints its version or opens |
| 0.2 | Create a GitHub repository with the folders above and a `.gitignore` | First commit is pushed, with no secrets |

## Phase 1: Backend setup

| Step | Files | Done when |
|---|---|---|
| 1.1 Project | `pom.xml`, `BookingApplication` | `mvn compile` succeeds |
| 1.2 Database | `docker-compose.yml`, `application.yml`, `.env.example` | App connects to PostgreSQL |
| 1.3 Tables | `V1__init.sql` with keys, constraints and indexes | Flyway creates all six tables |
| 1.4 Test base | `IntegrationTestBase` using Testcontainers | A startup test passes |
| 1.5 Errors | `ApiError`, `ApiException`, `GlobalExceptionHandler` | A test shows the JSON error format |

## Phase 2: Login and roles

| Step | Files | Done when |
|---|---|---|
| 2.1 Users | `User`, `Role`, `UserRepository` | A user saves and loads in a test |
| 2.2 Security and register | `SecurityConfig`, `AuthController`, `AuthService`, DTOs | Registration stores a BCrypt hash |
| 2.3 Login | `JwtService`, `JwtFilter` | Login returns a token that works |
| 2.4 Admin | `AdminSeeder` | No token gives 401, wrong role gives 403 |
| 2.5 Swagger | `OpenApiConfig` | APIs can be tried with a token |
| 2.6 Tests | `AuthIntegrationTest` | Good login, bad password and duplicate email pass |

## Phase 3: Shows and seats

| Step | Files | Done when |
|---|---|---|
| 3.1 Entities | `Show`, `ShowSeat`, repositories | Seats load for a show |
| 3.2 Admin API | `AdminShowController`, `ShowService`, DTOs | Admin creates a show with seats |
| 3.3 Public API | `ShowController` | Paginated list and seat map work |
| 3.4 Tests | `ShowIntegrationTest` | Invalid input and non-admin access are rejected |

## Phase 4: Holding seats (the most important)

| Step | Files | Done when |
|---|---|---|
| 4.1 Entities | `Booking`, `BookingSeat`, repositories, locking query | Seats lock in id order |
| 4.2 Hold | `BookingService`, `BookingController`, DTOs | A free seat is held, a taken one gives 409 |
| 4.3 Idempotency | Request hash and conflict handling | A retry returns the same booking |
| 4.4 Tests | `HoldIntegrationTest` | More than 6 seats and partial failure are handled |
| 4.5 Concurrency | `HoldConcurrencyTest` | 100 requests for one seat give 1 success |

## Phase 5: Payment, history, cancel, expiry

| Step | Files | Done when |
|---|---|---|
| 5.1 Payment | `Payment`, `MockPaymentGateway`, `PaymentService` | Paying twice creates one payment |
| 5.2 History | `GET /api/bookings` and `GET /api/bookings/{id}` | Users see only their own |
| 5.3 Cancel | Cancel logic, mock refund | Seats become free again |
| 5.4 Expiry | `ExpiryJob` | Unpaid holds are released |
| 5.5 Tests | `PaymentIntegrationTest`, `ExpiryJobTest` | Failed payment, expired hold and other-user access pass |

**Checkpoint:** the whole booking flow works in Swagger. Do not start the frontend before this.

## Phase 6: Frontend

| Step | Screens and files | Done when |
|---|---|---|
| 6.1 Setup | Vite project, router, `api/client.js`, `CorsConfig` in backend | The frontend can call the API |
| 6.2 Login | `Register`, `Login`, `AuthContext`, `ProtectedRoute` | Login survives a page refresh |
| 6.3 Shows | `ShowList` | Shows appear with pagination |
| 6.4 Seat map | `SeatMap`, `Seat` | Available, held, booked and selected look different |
| 6.5 Hold | Hold button with an `Idempotency-Key` | A taken seat shows a message and refreshes the map |
| 6.6 Payment | `Checkout` with countdown | Success and expiry are both handled |
| 6.7 My bookings | `MyBookings` | View and cancel work |
| 6.8 Admin | `AdminCreateShow` | Only admins can reach it |
| 6.9 Polish | Loading, empty and error states, mobile layout | Usable on a phone screen |

Make one `Idempotency-Key` per booking attempt and reuse it on retries. Keeping the token in `localStorage` is simple but exposed to script injection, so mention that trade-off in interviews.

## Phase 7: Testing the whole system

| Step | What to do | Done when |
|---|---|---|
| 7.1 Unit tests | Mockito tests for service rules | `mvn verify` passes |
| 7.2 Frontend tests | Vitest and React Testing Library: login, seat selection, countdown | `npm test` passes |
| 7.3 Manual run | Register, hold, pay, cancel, let a hold expire | Every path behaves correctly |
| 7.4 Two users | Try the same seat in two browsers | Only one gets it |
| 7.5 Security check | Try another user's booking and admin URLs | All are refused |

## Phase 8: Production touches

| Step | Files | Done when |
|---|---|---|
| 8.1 Redis | `CacheConfig`, cache in `ShowService` | Seat map is fresh after hold, pay, cancel and expiry |
| 8.2 Load test | k6 script | You have recorded response times before and after Redis |
| 8.3 Docker | Two Dockerfiles, `docker-compose.yml` | `docker compose up` runs everything |
| 8.4 CI | `.github/workflows/ci.yml` | Tests run on every push |
| 8.5 Deploy (optional) | A hosting service you choose, secrets set there | A public link works |

## Phase 9: Finish

| Step | What to do | Done when |
|---|---|---|
| 9.1 README | Diagram, screenshots, setup, measured results | A friend can run it from the README |
| 9.2 Resume | Add the project with real numbers only | Every claim can be shown in code |
| 9.3 Interview practice | Explain holding, payment and expiry aloud | You can do it without notes |

## After every step

1. Run the app and the tests.
2. Read the code and ask about any line you don't understand.
3. Commit, for example `step 4.2: hold seats`.
