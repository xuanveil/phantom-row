# Ticket Booking Backend

**Status:** Planned. A web app and REST API for booking seats at shows, built so that one seat is never sold twice.

## 1. Goals

- No double booking, even with many simultaneous requests
- A retried request never creates a second booking or charge
- Unpaid seat holds expire
- Behaviour proven by automated tests

**Out of scope for version 1:** real payments, microservices, Kafka.

## 2. Tech stack

| Purpose | Choice |
|---|---|
| Language and build | Java 17, Maven |
| Framework | Spring Boot (Web, Validation, Data JPA, Security) |
| Database | PostgreSQL, Flyway |
| Cache | Redis (added last) |
| Frontend | React, Vite, JavaScript |
| Auth | JWT, BCrypt |
| Tests | JUnit 5, Mockito, Testcontainers, Vitest, React Testing Library, k6 |
| Docs and running | Swagger UI, Docker Compose |

## 3. Requirements

**Users (USER and ADMIN roles)**
- Register and log in
- List shows and view the seats of a show
- Hold 1 to 6 seats for 5 minutes
- Pay for a held booking (mock payment)
- View and cancel their own bookings (cancel only before the show starts)

**Admin**
- Create a show with its seats and prices

**Quality**
- Users can see and change only their own bookings
- Passwords and secrets are never logged or committed to Git
- Lists are paginated
- Errors use one JSON format: `{"code": "SEAT_TAKEN", "message": "..."}`

## 4. API

| Method | Path | Access | Purpose |
|---|---|---|---|
| POST | `/api/auth/register` | Public | Create account |
| POST | `/api/auth/login` | Public | Get JWT |
| GET | `/api/shows` | Public | List shows |
| GET | `/api/shows/{id}/seats` | Public | Seat map |
| POST | `/api/admin/shows` | Admin | Create show and seats |
| POST | `/api/bookings` | User | Hold seats (needs `Idempotency-Key` header) |
| POST | `/api/bookings/{id}/pay` | Owner | Pay and confirm |
| GET | `/api/bookings` | User | My bookings |
| GET | `/api/bookings/{id}` | Owner | One booking, with hold expiry time |
| DELETE | `/api/bookings/{id}` | Owner | Cancel |

Status codes: 201 created, 400 bad input, 401 not logged in, 403 not allowed, 404 not found, 409 seat taken or hold expired, 422 idempotency key reused with different data.

## 5. Database

| Table | Main columns |
|---|---|
| `users` | id, email (unique), password_hash, role |
| `shows` | id, title, venue, starts_at |
| `show_seats` | id, show_id, seat_no, price_paise, status, booking_id, held_until |
| `bookings` | id, user_id, show_id, status, total_paise, idempotency_key, request_hash, expires_at |
| `booking_seats` | booking_id, seat_id, price_paise |
| `payments` | id, booking_id (unique), amount_paise, status |

- Unique: `(show_id, seat_no)` and `(user_id, idempotency_key)`
- Seat status: `AVAILABLE`, `HELD`, `BOOKED`
- Booking status: `PENDING`, `CONFIRMED`, `CANCELLED`, `EXPIRED`
- Money is stored as whole paise, never `float` or `double`

## 6. Rules that matter

**Holding seats (one transaction)**
1. Insert the booking. If the key already exists, return the earlier booking (or 422 if the request differs).
2. Lock the requested seat rows with `SELECT ... FOR UPDATE`, ordered by id to avoid deadlocks.
3. Each seat must be `AVAILABLE`, or `HELD` with an expired `held_until`.
4. If any seat fails, roll back everything and return 409.
5. Mark the seats `HELD` for this booking.

**Paying**
- Lock the booking, then its seats.
- If already `CONFIRMED`, return the same result without charging again.
- Confirm only if the booking is `PENDING` and still holds all its unexpired seats.
- The mock payment uses the booking id as its own idempotency key.

**Expiry:** a scheduled job marks old `PENDING` bookings `EXPIRED` and frees only seats still linked to them.

**Redis:** cache the seat map and clear it after a change is committed. PostgreSQL always decides whether a seat is free.

## 7. Tests (definition of done)

- [ ] 100 parallel requests for one seat: exactly 1 succeeds, 99 get 409
- [ ] Overlapping multi-seat requests: no partial bookings, no unhandled deadlocks
- [ ] Same idempotency key sent twice: one booking
- [ ] Paying twice: one payment
- [ ] Expired hold: payment rejected, seat bookable again
- [ ] User A cannot view or cancel user B's booking

Run concurrency tests against real PostgreSQL (Testcontainers), not H2.

## 8. Milestones

See `BUILD_PLAN.md`: setup, login, shows, seat holding, payment, frontend, testing, Redis and deployment, finish.

## 9. Interview notes

Be ready to explain:
- Why checking a seat and then updating it, without a lock, fails
- Pessimistic vs optimistic locking, and why this design picks one
- What `@Transactional` does, and when it does not roll back
- How idempotency differs from preventing double booking
- Why Redis is not the source of truth
- What would change with a real payment gateway (timeouts, webhooks, refunds)
