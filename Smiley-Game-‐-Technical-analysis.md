---

## 5. Smiley Game

### 5.1 UI Changes

| Area | Change Required |
|---|---|
| Header | New component to display coins |
| Footer | New component to display smileys and play game |
| Feed View | New animations for smiley game result (win/lose) |
| Result Bottom Sheet | New bottom sheet shown after first game to every user |
| How to Play | New screen with game rules, dynamically controlled via Firebase |
| Leaderboard | New screen + new tab to access it |

---

### 5.2 Firebase Architecture

- **UID replacement:** Anonymous UID is replaced by Principal ID via Cloud Function
- **Game data:** Stored in Firestore Database
- **Win/Loss logic:** Determined by Cloud Function

#### Auth Flow

1. App launches → signs in anonymously (gets temporary UID + ID token)
2. App generates/collects Principal ID (device-side)
3. App calls secure HTTPS Cloud Function with Principal ID
4. Function creates a new Auth user with `UID == principal_id`, mints a custom token, deletes the old anonymous user, and returns the token
5. App signs out → signs in with custom token → all Firebase services now see Principal ID as UID

#### App-Side Responsibilities

- Handle Firebase anonymous auth using Principal ID
- Handle smiley game data per video
- Handle leaderboard data and new tab addition

---

### 5.3 Firestore Schema

#### Config

**Path:** `config/smiley_game_v1`
```json
{
  "available_smileys": [
    {
      "id": "String",
      "image_name": "String",
      "is_active": true
    }
  ],
  "loss_penalty": 0
}
```

#### Smiley Game Rules

**Path:** `smiley_game_rules`
```json
[
  {
    "id": "String",
    "name": "String",
    "thumbnail_url": "String",
    "body": [
      {
        "type": "String",
        "content": ["String"],
        "colors": ["String"]
      }
    ]
  },
  {
    "id": "String",
    "name": "String",
    "thumbnail_url": "String",
    "body": [
      {
        "type": "String",
        "image_urls": ["String"]
      },
      {
        "type": "String",
        "content": ["String"],
        "colors": ["String"]
      }
    ]
  }
]
```

---

### 5.4 Cloud Functions

#### `POST /exchange_principal_id`

**Endpoint:** `https://us-central1-yral-staging.cloudfunctions.net/exchange_principal_id`

**Headers:**
```
Content-Type: application/json
Authorization: Bearer <ID_TOKEN>
X-Firebase-AppCheck: <APP_CHECK_TOKEN>
```

**Parameters:**

| Field | Type |
|---|---|
| `principal_id` | String |

**Success Response:**
```json
{
  "token": "String",
  "coins": 0
}
```

**Failure Response:**
```json
{
  "error": {
    "code": "String",
    "message": "String"
  }
}
```

**Predefined Error Codes:**

`INVALID_PRINCIPAL_ID` · `PRINCIPAL_TAKEN` · `MISSING_ID_TOKEN` · `ID_TOKEN_INVALID` · `APPCHECK_INVALID` · `TOKEN_SIGN_ERROR` · `FIRESTORE_ERROR` · `INTERNAL`

**Flow:**
1. Anonymous sign-in via Firebase (only if current user is nil)
2. Get `ID_TOKEN` and `APP_CHECK_TOKEN` for current user → call cloud function
3. On success → sign in with custom token and store coins

---

#### `POST /cast_vote` *(WIP)*

**Endpoint:** `https://us-central1-yral-staging.cloudfunctions.net/cast_vote`

**Headers:**
```
Content-Type: application/json
Authorization: Bearer <ID_TOKEN>
X-Firebase-AppCheck: <APP_CHECK_TOKEN>
```

**Parameters:**

| Field | Type |
|---|---|
| `principal_id` | String |
| `video_id` | String |
| `smiley_id` | String |

**Success Response:**
```json
{
  "outcome": "String",
  "coins": 0,
  "coin_delta": 0,
  "smiley": {
    "id": "String",
    "image_name": "String",
    "is_active": true
  }
}
```

**Failure Response:**
```json
{
  "error": {
    "code": "String",
    "message": "String"
  }
}
```

---

### 5.5 App Launch Flow (with SATs API)

1. **Principal Exchange** — Call `exchangePrincipal` cloud function on first launch or after login/logout. Returns custom token for auth.
2. **Fetch User Balance** — Immediately after step 1, call the Get Balance API to retrieve the user's SATs balance from backend.
3. **Sync to Firestore** — Update user's balance in Firestore as a non-blocking background call (foreground only, typically completes within ~200ms).
4. **Cast Vote** — Existing vote-casting logic via cloud function remains unchanged.

#### ⚠️ Failure Handling

If the **Get Balance API fails**, the Smiley Game is **disabled for that session** — user's SATs balance cannot be validated or displayed.

---

### 5.6 Firestore Security Rules

| Action | Result |
|---|---|
| Read `users/me` | ✅ Allowed |
| Read `users/anotherUser` | ✅ Allowed |
| Update `users/me` → coins +250 (balance ≥ 0) | ✅ Allowed |
| Update `users/me` → coins –10 (would drop < 0) | ❌ Denied |
| Update `users/me` → `{coins: 50, displayName: "Al"}` | ❌ Denied — only `coins` may change |
| Update `users/anotherUser` → coins +1 | ❌ Denied |
| Create `users/me` document from client | ❌ Denied |
| Delete `users/me` document from client | ❌ Denied |
| Read `users/*/transactions/*` | ✅ Allowed |
| Write a new `transactions/*` row from client | ❌ Denied |
| Read `config/smiley_game_v1` | ✅ Allowed |
| Write `config/smiley_game_v1` | ❌ Denied |
| Read `videos/vid123` or `videos/vid123/tallies/*` | ✅ Allowed |
| Write to `videos/vid123/tallies/*` or add new video doc | ❌ Denied |
| Call `cast_vote` Cloud Function | ✅ Succeeds — runs with Admin SDK (bypasses rules) |