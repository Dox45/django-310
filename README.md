# Privacy Settings API (Django)

An authenticated Django API for managing user-specific privacy settings with strict Enum value validation. 

## Tech Stack
* **Framework**: Django 5.1.15 & Django REST Framework 3.14.0
* **Database**: SQLite (default setup)
* **Authentication**: DRF TokenAuthentication and SessionAuthentication

---

## Data Schema & Allowed Enums

The user's settings are associated 1-to-1 with the Django standard `User` model. The following enum values are strictly validated and permitted:

### 1. `profile_visibility`
* **`PUBLIC`** (Default)
* **`PRIVATE`**
* **`FRIENDS`**

### 2. `activity_status`
* **`EVERYONE`** (Default)
* **`FRIENDS`**
* **`NOONE`**

### 3. `direct_messages`
* **`EVERYONE`** (Default)
* **`FRIENDS`**
* **`NOONE`**

---

## API Endpoints

All endpoints require authentication (e.g. via `Authorization: Token <token>`).

### 1. Retrieve Privacy Settings
* **Method**: `GET`
* **Path**: `/privacy-settings/`
* **Expected Response (`200 OK`)**:
  ```json
  {
    "profile_visibility": "PUBLIC",
    "activity_status": "EVERYONE",
    "direct_messages": "EVERYONE"
  }
  ```

### 2. Update Privacy Settings
* **Method**: `PUT`
* **Path**: `/privacy-settings/`
* **Payload Examples**:
  * **Full/Partial Update**:
    ```json
    {
      "profile_visibility": "PRIVATE",
      "activity_status": "FRIENDS"
    }
    ```
  * **Response (`200 OK`)**:
    ```json
    {
      "profile_visibility": "PRIVATE",
      "activity_status": "FRIENDS",
      "direct_messages": "EVERYONE"
    }
    ```
  * **Invalid Value Error (`400 Bad Request`)**:
    ```json
    {
      "profile_visibility": [
        "Invalid choice 'INVALID_VALUE'. Must be one of: ['PUBLIC', 'PRIVATE', 'FRIENDS']"
      ]
    }
    ```
  * **Extraneous Field Error (`400 Bad Request`)**:
    ```json
    {
      "error": "Unexpected fields: ['unknown_field']. Only ['profile_visibility', 'activity_status', 'direct_messages'] are accepted."
    }
    ```

---

## Setup and Running Instructions

### 1. Database Migrations
Apply migrations to initialize the SQLite database structure:
```bash
python3 manage.py migrate
```

### 2. Run Automated Contract Tests
Execute the comprehensive contract test suite:
```bash
python3 manage.py test
```

### 3. Run Development Server
```bash
python3 manage.py runserver
```

---

## Quick API Test Script (cURL)

1. Create a user:
   ```bash
   python3 manage.py createsuperuser --username ace --email ace@example.com
   ```
2. Generate an API Token:
   ```bash
   python3 manage.py drf_create_token ace
   ```
3. Request Settings:
   ```bash
   curl -X GET http://127.0.0.1:8000/privacy-settings/ \
     -H "Authorization: Token <YOUR_TOKEN>"
   ```
4. Update Settings:
   ```bash
   curl -X PUT http://127.0.0.1:8000/privacy-settings/ \
     -H "Authorization: Token <YOUR_TOKEN>" \
     -H "Content-Type: application/json" \
     -d '{"profile_visibility": "PRIVATE", "activity_status": "FRIENDS"}'
   ```
