# Workout App Backend — Build Plan

Backend for a workout app with **AI-generated workout plans**, **calculations** (nutrition, recovery, load), and **WHOOP integration**. Built on Rails 7.1 (Ruby 3.3).

---

## 1. Foundation (Auth & Core Models)

**Goal:** Users can sign up, sign in, and own their data.

| Task | Details |
|------|--------|
| **Authentication** | Add `bcrypt` (or Devise), `has_secure_password`, sessions/cookies. Consider JWT if you plan a separate mobile/frontend. |
| **User model** | `User` with email, password_digest, name, optional: height, weight, birth_date, max_heart_rate (for calculations). |
| **API vs HTML** | Decide: API-only (JSON) or mixed (HTML + API). If API-only, add `rails-api`-style setup and CORS. |

**Deliverables:** Sign up, login, logout; current user in controllers; basic user profile.

---

## 2. WHOOP Integration

**Goal:** Connect a user’s WHOOP account and sync recovery, strain, sleep, and workouts.

| Task | Details |
|------|--------|
| **WHOOP Developer** | Register app at [developer.whoop.com](https://developer.whoop.com), get Client ID & Secret, set redirect URI. |
| **OAuth2 flow** | Implement OAuth2 (authorization URL, callback, token exchange). Use `oauth2` gem or `omniauth-whoop` if available. Store tokens per user. |
| **Token storage** | New model (e.g. `WhoopConnection`): `user_id`, `access_token`, `refresh_token`, `expires_at`. Encrypt tokens (Rails credentials or `attr_encrypted`). Refresh before expiry (WHOOP suggests ~1 hour). |
| **Sync jobs** | Background jobs (Active Job + e.g. Solid Queue or Sidekiq) to: (1) refresh WHOOP token, (2) fetch recovery, cycle, sleep, workout. |
| **Local models** | Store normalized data so you’re not calling WHOOP on every request: e.g. `RecoverySnapshot`, `SleepLog`, `WhoopWorkout` with `user_id`, `date`/`occurred_at`, and key fields (recovery score, strain, sleep performance, etc.). |
| **Webhooks (optional)** | WHOOP may offer webhooks for real-time updates; add later if needed. |

**Deliverables:** “Connect WHOOP” flow, token refresh, synced recovery/sleep/workout data in your DB, and a way to trigger/retry sync (admin or user action).

---

## 3. Calculations Engine

**Goal:** Compute what the user “needs” (training load, recovery readiness, optional nutrition).

| Task | Details |
|------|--------|
| **Inputs** | User profile (age, weight, height, max HR), WHOOP data (recovery, strain, sleep), and optionally manual inputs (goals, rest days). |
| **Training load / readiness** | Use WHOOP recovery score and recent strain to decide: “hard day”, “easy day”, “rest”. Simple rules first (e.g. recovery &lt; 33% → suggest rest or easy). |
| **Volume / intensity** | Optional: use strain and recovery to suggest weekly volume (e.g. “today do 70% of normal volume”). |
| **Nutrition (optional)** | If you add nutrition: rough calorie/macro estimates from weight and activity (e.g. TDEE + goal). Keep in a dedicated service object. |
| **Service objects** | Put logic in `app/services/` (e.g. `RecoveryReadinessService`, `TrainingLoadCalculator`, `NutritionEstimator`). Keep controllers thin. |

**Deliverables:** Services that return “today’s recommendation” (rest/easy/moderate/hard) and optional nutrition numbers; endpoints or methods that use these services.

---

## 4. AI Workout Plans (Agent)

**Goal:** An AI agent that generates and adjusts workout plans based on user and WHOOP data.

| Task | Details |
|------|--------|
| **Provider** | Choose an LLM API: OpenAI, Anthropic, or Azure OpenAI. Use environment variables for API keys. |
| **Prompt context** | Send the AI: user profile (age, goals, experience), recent WHOOP recovery/strain/sleep, today’s “readiness” from your calculations, and optional preferences (e.g. “no running”, “3 days/week”). |
| **Structured output** | Prefer structured JSON for plans (e.g. exercises, sets, reps, RPE, notes). Define a schema and parse it (or use tool/function calling if the provider supports it). |
| **Storing plans** | Model e.g. `WorkoutPlan` (user_id, generated_at, plan_type: “daily”/“weekly”), with `WorkoutPlanItem` (exercise, sets, reps, rest, notes) or a JSON column for the full plan. |
| **Idempotency / versioning** | Optionally version plans (e.g. “regenerate for today”) so the user can see history. |
| **Safety & cost** | Set max tokens, timeouts, and rate limits; avoid sending unnecessary PII to the AI. |

**Deliverables:** Service that calls the LLM with context and returns a structured plan; endpoint to “generate plan for today” (and optionally “regenerate”); persistence of generated plans.

---

## 5. API Design (if you have a separate frontend)

**Goal:** Clear, consistent API for the frontend or mobile app.

| Task | Details |
|------|--------|
| **REST or RPC** | REST: e.g. `GET /api/v1/readiness`, `POST /api/v1/workout_plans/generate`, `GET /api/v1/whoop/recovery`. Or a few RPC-style endpoints if you prefer. |
| **Versioning** | Prefix routes with `api/v1`. |
| **Auth** | Use the same session (cookie) or token (e.g. JWT) for API requests. |
| **Responses** | Consistent JSON shape: `{ data: ..., meta: ..., errors: ... }`. Use jbuilder or serializers (e.g. `jsonapi-serializer`). |
| **Errors** | Standard HTTP status codes and a shared error format. |

**Deliverables:** Documented endpoints for auth, WHOOP status/sync, readiness/calculations, and AI plan generation.

---

## 6. Suggested Order of Work

1. **Foundation** — Auth + User model + basic profile.
2. **WHOOP** — OAuth, token storage, one-time “fetch recovery” (or one endpoint) to validate the pipeline.
3. **Calculations** — Readiness + training load using WHOOP + user data.
4. **AI agent** — One “generate plan for today” flow using readiness + WHOOP summary.
5. **Polish** — Recurring WHOOP sync jobs, plan history, optional nutrition, then API polish and docs.

---

## 7. Tech Checklist

- [ ] **Auth:** bcrypt (or Devise), session or JWT.
- [ ] **WHOOP:** OAuth2 client, token storage (encrypted), refresh job.
- [ ] **Background jobs:** Active Job + Solid Queue (Rails 8 default) or Sidekiq + Redis.
- [ ] **HTTP:** `Net::HTTP` or `Faraday` for WHOOP and LLM APIs.
- [ ] **Secrets:** Store WHOOP client secret and LLM API key in Rails credentials or env (e.g. `ENV["OPENAI_API_KEY"]`).
- [ ] **Database:** Migrations for User, WhoopConnection, RecoverySnapshot (or similar), WorkoutPlan, etc.

---

## 8. WHOOP Data You’ll Use (summary)

From [WHOOP Developer](https://developer.whoop.com):

- **Recovery:** score, HRV, resting heart rate.
- **Cycle:** daily strain, average heart rate.
- **Workout:** activity strain, average HR, Strength Trainer.
- **Sleep:** performance %, duration per stage.
- **Profile:** body measurements, max heart rate.

Use recovery + strain + sleep as the main inputs for “readiness” and for the AI context.

---

## Next Step

Start with **§1 Foundation**: add User + authentication, then one protected route (e.g. “dashboard” or “profile”). After that, implement **§2 WHOOP** (OAuth + one sync), then wire **§3 Calculations** and **§4 AI** on top.

If you tell me your preferred auth (session vs JWT) and whether you want API-only or HTML too, the next concrete step can be a short “Step 1” implementation checklist (files to add, exact gems, and code snippets).
