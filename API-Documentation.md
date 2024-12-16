## Introduction

API ini memberikan fungsionalitas untuk mengelola pengguna (registrasi, login, logout), pertanyaan, jawaban, dan like. Selain itu, API juga memungkinkan verifikasi email pengguna setelah registrasi.

### Base URL
Semua rute API diakses melalui:  
http://localhost:8000

### Authentication
API ini menggunakan **JWT** (JSON Web Token) untuk autentikasi. Setiap kali pengguna ingin mengakses data yang dilindungi, mereka perlu mengirimkan token yang valid di header permintaan HTTP mereka.

---

## Routes Overview

### 1. **User Authentication**

#### a. Register
- **URL**: `/api/register`
- **Method**: `POST`
- **Description**: Mendaftarkan pengguna baru dan menghasilkan token JWT.
- **Request Payload**:
    ```json
    {
        "name": "John Doe",
        "email": "johndoe@example.com",
        "password": "password123",
        "password_confirmation": "password123"
    }
    ```
- **Response**:
    ```json
    {
        "user": {
            "id": 1,
            "name": "John Doe",
            "email": "johndoe@example.com"
        },
        "token": "<jwt_token>"
    }
    ```
- **Status Codes**:
    - `201 Created` - Berhasil mendaftar
    - `422 Unprocessable Entity` - Validasi gagal

#### b. Login
- **URL**: `/api/login`
- **Method**: `POST`
- **Description**: Mengautentikasi pengguna dan mengembalikan token JWT.
- **Request Payload**:
    ```json
    {
        "email": "johndoe@example.com",
        "password": "password123"
    }
    ```
- **Response**:
    ```json
    {
        "token": "<jwt_token>",
        "user": {
            "id": 1,
            "name": "John Doe",
            "email": "johndoe@example.com"
        }
    }
    ```
- **Status Codes**:
    - `200 OK` - Login berhasil
    - `401 Unauthorized` - Kredensial tidak valid

#### c. Logout
- **URL**: `/api/logout`
- **Method**: `POST`
- **Description**: Mengeluarkan pengguna dengan menginvalidasi token JWT.
- **Response**:
    ```json
    {
        "message": "Logged out successfully"
    }
    ```
- **Status Codes**:
    - `200 OK` - Logout berhasil
    - `500 Internal Server Error` - Terjadi kesalahan

### 2. **Questions**

#### a. Get All Questions
- **URL**: `/api/questions`
- **Method**: `GET`
- **Description**: Mendapatkan semua pertanyaan yang tersedia.
- **Response**:
    ```json
    [
        {
            "id": 1,
            "title": "How to use Laravel?",
            "content": "Content of the question",
            "user": {
                "id": 1,
                "name": "John Doe"
            },
            "topic": {
                "id": 1,
                "name": "Laravel"
            }
        }
    ]
    ```

#### b. Get Single Question
- **URL**: `/api/questions/{id}`
- **Method**: `GET`
- **Description**: Mendapatkan detail pertanyaan berdasarkan ID.
- **Response**:
    ```json
    {
        "id": 1,
        "title": "How to use Laravel?",
        "content": "Content of the question",
        "user": {
            "id": 1,
            "name": "John Doe"
        },
        "topic": {
            "id": 1,
            "name": "Laravel"
        },
        "answers": [
            {
                "id": 1,
                "content": "Use the Laravel documentation",
                "user": {
                    "id": 2,
                    "name": "Jane Doe"
                }
            }
        ]
    }
    ```

#### c. Create Question
- **URL**: `/api/questions`
- **Method**: `POST`
- **Description**: Membuat pertanyaan baru.
- **Request Payload**:
    ```json
    {
        "topic_id": 1,
        "title": "How to use Laravel?",
        "content": "Content of the question"
    }
    ```
- **Response**:
    ```json
    {
        "id": 1,
        "title": "How to use Laravel?",
        "content": "Content of the question",
        "user_id": 1,
        "topic_id": 1
    }
    ```
- **Status Codes**:
    - `201 Created` - Pertanyaan berhasil dibuat
    - `422 Unprocessable Entity` - Validasi gagal

#### d. Update Question
- **URL**: `/api/questions/{id}`
- **Method**: `PUT`
- **Description**: Memperbarui pertanyaan yang ada.
- **Request Payload**:
    ```json
    {
        "title": "Updated title",
        "content": "Updated content"
    }
    ```
- **Response**:
    ```json
    {
        "id": 1,
        "title": "Updated title",
        "content": "Updated content"
    }
    ```
- **Status Codes**:
    - `200 OK` - Pertanyaan berhasil diperbarui
    - `404 Not Found` - Pertanyaan tidak ditemukan

#### e. Delete Question
- **URL**: `/api/questions/{id}`
- **Method**: `DELETE`
- **Description**: Menghapus pertanyaan berdasarkan ID.
- **Response**:
    ```json
    {
        "message": "Question deleted successfully"
    }
    ```
- **Status Codes**:
    - `200 OK` - Pertanyaan berhasil dihapus
    - `404 Not Found` - Pertanyaan tidak ditemukan

### 3. **Answers**

#### a. Get All Answers
- **URL**: `/api/answers`
- **Method**: `GET`
- **Description**: Mendapatkan semua jawaban yang ada.
- **Response**:
    ```json
    [
        {
            "id": 1,
            "content": "This is an answer",
            "title": "Answer Title",
            "user": {
                "id": 1,
                "name": "John Doe"
            }
        }
    ]
    ```

#### b. Create Answer
- **URL**: `/api/answers`
- **Method**: `POST`
- **Description**: Membuat jawaban baru untuk pertanyaan tertentu.
- **Request Payload**:
    ```json
    {
        "question_id": 1,
        "content": "This is a new answer",
        "title": "New Answer"
    }
    ```
- **Response**:
    ```json
    {
        "id": 1,
        "content": "This is a new answer",
        "title": "New Answer",
        "user_id": 1
    }
    ```
- **Status Codes**:
    - `201 Created` - Jawaban berhasil dibuat
    - `422 Unprocessable Entity` - Validasi gagal

#### c. Update Answer
- **URL**: `/api/answers/{id}`
- **Method**: `PUT`
- **Description**: Memperbarui jawaban yang ada.
- **Request Payload**:
    ```json
    {
        "content": "Updated answer content",
        "title": "Updated title"
    }
    ```
- **Response**:
    ```json
    {
        "id": 1,
        "content": "Updated answer content",
        "title": "Updated title"
    }
    ```

#### d. Delete Answer
- **URL**: `/api/answers/{id}`
- **Method**: `DELETE`
- **Description**: Menghapus jawaban berdasarkan ID.
- **Response**:
    ```json
    {
        "message": "Answer deleted successfully"
    }
    ```

### 4. **Likes**

#### a. Create Like
- **URL**: `/api/likes`
- **Method**: `POST`
- **Description**: Memberikan like pada jawaban atau pertanyaan.
- **Request Payload**:
    ```json
    {
        "entity_type": "answer",
        "entity_id": 1
    }
    ```

#### b. Delete Like
- **URL**: `/api/likes/{id}`
- **Method**: `DELETE`
- **Description**: Menghapus like yang telah diberikan.

### 5. **User Profile**

#### a. Get Authenticated User (api/me)
- **URL**: `/api/me`
- **Method**: `GET`
- **Description**: Mendapatkan informasi pengguna yang sedang login berdasarkan token JWT yang diberikan.
- **Authentication**: Token JWT diperlukan di header `Authorization`.
- **Response**:
    ```json
    {
        "id": 1,
        "name": "John Doe",
        "email": "johndoe@example.com"
    }
    ```
- **Status Codes**:
    - `200 OK` - Pengguna berhasil ditemukan
    - `401 Unauthorized` - Token tidak valid atau tidak ada
**User Profile Management Documentation**  

### a. Update Authenticated User Profile (api/me)  
**URL**: `/api/me`  
**Method**: `PUT`  
**Description**: Mengupdate informasi profil pengguna yang sedang login. Hanya data yang disediakan dalam permintaan akan diperbarui.  
**Authentication**: Token JWT diperlukan di header `Authorization`.  

#### Request Body:
```json
{
    "username": "new_username",
    "email": "new_email@example.com",
    "password": "newpassword",
    "password_confirmation": "newpassword"
}
```

#### Validation Rules:
- `username`: String, maksimum 255 karakter, harus unik di database kecuali untuk pengguna yang sedang login.  
- `email`: Format email yang valid, maksimum 255 karakter, harus unik di database kecuali untuk pengguna yang sedang login.  
- `password`: Minimum 6 karakter, harus dikonfirmasi dengan `password_confirmation`.

#### Response:  
**Success (200 OK)**  
```json
{
    "message": "Profile updated successfully",
    "user": {
        "id": 1,
        "username": "new_username",
        "email": "new_email@example.com"
    }
}
```

**Error (Validation)**  
Status: `422 Unprocessable Entity`  
```json
{
    "errors": {
        "email": ["The email has already been taken."],
        "password": ["The password confirmation does not match."]
    }
}
```

**Error (Unauthorized)**  
Status: `401 Unauthorized`  
```json
{
    "message": "Unauthenticated."
}
```

---

### b. Delete Authenticated User Account (api/me)  
**URL**: `/api/me`  
**Method**: `DELETE`  
**Description**: Menghapus akun pengguna yang sedang login setelah memverifikasi password.  
**Authentication**: Token JWT diperlukan di header `Authorization`.  

#### Request Body:
```json
{
    "password": "currentpassword"
}
```

#### Validation Rules:
- `password`: Diperlukan, harus cocok dengan password pengguna saat ini.

#### Response:  
**Success (200 OK)**  
```json
{
    "message": "Account deleted successfully"
}
```

**Error (Validation)**  
Status: `422 Unprocessable Entity`  
```json
{
    "errors": {
        "password": ["Password yang Anda masukkan salah."]
    }
}
```

**Error (Unauthorized)**  
Status: `401 Unauthorized`  
```json
{
    "message": "Unauthenticated."
}
```

### 6. **Users**

#### a. Get All Users (api/users)
- **URL**: `/api/users`
- **Method**: `GET`
- **Description**: Mendapatkan daftar semua pengguna yang terdaftar di sistem.
- **Authentication**: Token JWT diperlukan di header `Authorization`.
- **Response**:
    ```json
    [
        {
            "id": 1,
            "name": "John Doe",
            "email": "johndoe@example.com"
        },
        {
            "id": 2,
            "name": "Jane Smith",
            "email": "janesmith@example.com"
        }
    ]
    ```
- **Status Codes**:
    - `200 OK` - Daftar pengguna berhasil diambil
    - `401 Unauthorized` - Token tidak valid atau tidak ada

#### b. Get Single User (api/users/{id})
- **URL**: `/api/users/{id}`
- **Method**: `GET`
- **Description**: Mendapatkan detail informasi pengguna berdasarkan ID.
- **Authentication**: Token JWT diperlukan di header `Authorization`.
- **Response**:
    ```json
    {
        "id": 1,
        "name": "John Doe",
        "email": "johndoe@example.com"
    }
    ```
- **Status Codes**:
    - `200 OK` - Pengguna berhasil ditemukan
    - `404 Not Found` - Pengguna tidak ditemukan
    - `401 Unauthorized` - Token tidak valid atau tidak ada

---

## Error Handling

Setiap permintaan yang gagal akan mengembalikan status kode HTTP yang sesuai dan pesan error:
- `401 Unauthorized` - Token tidak valid atau tidak ada
- `403 Forbidden` - A

kses tidak diizinkan
- `422 Unprocessable Entity` - Validasi gagal
- `404 Not Found` - Data tidak ditemukan
- `500 Internal Server Error` - Terjadi kesalahan server

---