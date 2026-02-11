# 🛜 G-Match API Documentation

> GIST 기숙사 룸메이트 매칭 서비스 G-Match의 API 명세서입니다.

<br>

## 📋 목차
- [Account API](#account-api)
  - [Auth API](#auth-api)
  - [Registration API](#registration-api)
  - [User Info API](#user-info-api)
  - [Account Management API](#account-management-api)
- [Match API](#match-api)
  - [Profile API](#profile-api)
  - [Matching API](#matching-api)

<br>
<br>

## Base URL
```
https://api.g-match.com/api/v1alpha1
```

## 공통 응답 형식
모든 API 응답은 다음 형식을 따릅니다:

```json
{
  "success": true,
  "message": "Success message",
  "data": {}
}
```

에러 응답:
```json
{
  "success": false,
  "error": "error_code",
  "message": "Error description"
}
```

<br>

# Account API

## Auth API

### 1. GIST IdP 로그인/회원가입 시작

**Endpoint:** `GET /account/auth/oidc/login`

**Description:** GIST IdP OIDC 인증을 시작합니다. 기존 사용자는 로그인, 신규 사용자는 회원가입 플로우가 진행됩니다.

**Query Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| redirect_after | string | No | 인증 완료 후 리다이렉트할 클라이언트 URL |

**Response (302 Redirect):**
```
Location: https://idp.gist.ac.kr/authorize?...
```

**Response (JSON, AJAX 요청 시):**
```json
{
  "success": true,
  "authorization_url": "https://idp.gist.ac.kr/authorize?..."
}
```

<br>

### 2. GIST IdP OIDC Callback

**Endpoint:** `GET /account/auth/oidc/callback`

**Description:** GIST IdP에서 인증 후 리다이렉트되는 콜백 엔드포인트입니다.

**Query Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| code | string | Yes | Authorization code |
| state | string | Yes | State parameter |
| error | string | No | Error code (if any) |
| error_description | string | No | Error description |

**Response (302 Redirect to Frontend):**

기존 사용자:
```
Location: https://g-match.com/auth/callback?is_new_user=false&redirect_after=...
```

신규 사용자:
```
Location: https://g-match.com/auth/callback?is_new_user=true&registration_token=...&redirect_after=...
```

복구 필요 사용자:
```
Location: https://g-match.com/auth/callback?needs_recovery=true&user_email=...&recovery_token=...
```

**Cookies Set:**
- `reg_sid`: 회원가입 세션 ID (신규 사용자만, 30분 유효)

<br>

### 3. 로그아웃

**Endpoint:** `POST /account/auth/logout`

**Description:** 현재 세션을 종료하고 로그아웃합니다.

**Required Headers:**
- `Cookie`: Django session cookie (로그인 필요)

**Response (200 OK):**
```json
{
  "success": true,
  "message": "로그아웃되었습니다."
}
```

**Error Response (401 Unauthorized):**
```json
{
  "success": false,
  "error": "Authentication required",
  "message": "로그인이 필요합니다."
}
```

<br>

## Registration API

### 1. 약관 내용 조회

**Endpoint:** `GET /account/auth/registration/agree`

**Description:** 서비스 이용약관 및 개인정보 처리방침 내용을 조회합니다.

**Response (200 OK):**
```json
{
  "success": true,
  "terms_of_service": {
    "title": "서비스 이용약관",
    "content": "서비스 이용약관 내용..."
  },
  "privacy_policy": {
    "title": "개인정보 처리방침",
    "content": "개인정보 처리방침 내용..."
  }
}
```

<br>

### 2. 약관 동의 (회원가입 Step 1)

**Endpoint:** `POST /account/auth/registration/agree`

**Description:** 서비스 이용약관 및 개인정보 처리방침에 동의합니다. GIST IdP OIDC 인증 후 호출해야 합니다.

**Required Headers:**
| Name | Type | Description |
|------|------|-------------|
| X-Registration-Token | string | 회원가입 토큰 (OIDC 콜백에서 받음) |
| Cookie | string | reg_sid 쿠키 (OIDC 콜백에서 설정) |

**Request Body:**
```json
{
  "terms_of_service": true,
  "privacy_policy": true
}
```

**Request Body Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| terms_of_service | boolean | Yes | 서비스 이용약관 동의 (true만 가능) |
| privacy_policy | boolean | Yes | 개인정보 처리방침 동의 (true만 가능) |

**Response (200 OK):**
```json
{
  "success": true,
  "message": "약관 동의가 완료되었습니다.",
  "registration_token": "new_token_for_next_step",
  "next_step": "/api/v1alpha1/account/auth/registration/basic-info"
}
```

**Error Response (401 Unauthorized):**
```json
{
  "success": false,
  "error": "Authentication required",
  "message": "GIST IdP 인증이 필요합니다.",
  "login_url": "/api/v1alpha1/account/auth/oidc/login"
}
```

<br>

### 3. 기본정보 입력 필드 조회

**Endpoint:** `GET /account/auth/registration/basic-info`

**Description:** 회원가입 시 입력 가능한 추가 정보 필드를 조회합니다.

**Required Headers:**
| Name | Type | Description |
|------|------|-------------|
| X-Registration-Token | string | 회원가입 토큰 (약관 동의 완료 후 받음) |
| Cookie | string | reg_sid 쿠키 |

**Response (200 OK):**
```json
{
  "success": true,
  "fields": {
    "gender": {
      "type": "string",
      "required": true,
      "choices": ["M", "F"],
      "description": "성별 (M: 남성, F: 여성) - 필수"
    },
    "nickname": {
      "type": "string",
      "required": true,
      "min_length": 2,
      "max_length": 20,
      "description": "닉네임 (2~20자) - 필수"
    }
  },
  "note": "email, name, student_id, phone_number는 GIST IdP에서 제공됩니다. gender와 nickname은 필수 입력 항목입니다."
}
```

<br>

### 4. 기본정보 등록 및 회원가입 완료 (Step 2)

**Endpoint:** `POST /account/auth/registration/basic-info`

**Description:** 추가 정보를 입력하고 회원가입을 완료합니다. 약관 동의 완료 후 호출해야 합니다.

**Required Headers:**
| Name | Type | Description |
|------|------|-------------|
| X-Registration-Token | string | 회원가입 토큰 (약관 동의 완료 후 받음) |
| Cookie | string | reg_sid 쿠키 |

**Request Body:**
```json
{
  "gender": "M",
  "nickname": "지스트매치"
}
```

**Request Body Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| gender | string | Yes | 성별 (M 또는 F) |
| nickname | string | Yes | 닉네임 (2~20자) |

**Response (201 Created):**
```json
{
  "success": true,
  "message": "회원가입이 완료되었습니다.",
  "user": {
    "user_id": "550e8400-e29b-41d4-a716-446655440000",
    "email": "user@gist.ac.kr",
    "name": "홍길동",
    "student_id": "20241234"
  }
}
```

**Error Response (401 Unauthorized - 약관 동의 필요):**
```json
{
  "success": false,
  "error": "Agreement required",
  "message": "약관 동의가 필요합니다.",
  "redirect_to": "/api/v1alpha1/account/auth/registration/agree"
}
```

<br>

## User Info API

### 1. 사용자 정보 조회

**Endpoint:** `GET /account/info`

**Description:** 현재 로그인한 사용자의 정보를 조회합니다.

**Required Headers:**
- `Cookie`: Django session cookie (로그인 필요)

**Response (200 OK):**
```json
{
  "success": true,
  "user": {
    "user_id": "550e8400-e29b-41d4-a716-446655440000",
    "email": "user@gist.ac.kr",
    "gist_id": "gist_idp_sub_12345",
    "name": "홍길동",
    "student_id": "20241234",
    "phone_number": "010-1234-5678",
    "nickname": "지스트매치",
    "gender": "M",
    "date_joined": "2024-01-01T00:00:00Z",
    "is_oidc_user": true
  }
}
```

<br>

### 2. 사용자 정보 수정

**Endpoint:** `POST /account/info` 또는 `PUT /account/info`

**Description:** 현재 로그인한 사용자의 정보를 수정합니다. email, name, student_id, phone_number는 GIST IdP에서 관리하므로 수정할 수 없습니다.

**Required Headers:**
- `Cookie`: Django session cookie (로그인 필요)

**Request Body:**
```json
{
  "nickname": "새로운닉네임"
}
```

**Request Body Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| nickname | string | No | 닉네임 (2~20자, 매칭 진행 중에는 변경 불가) |

**Response (200 OK):**
```json
{
  "success": true,
  "message": "사용자 정보가 수정되었습니다.",
  "user": {
    "user_id": "550e8400-e29b-41d4-a716-446655440000",
    "email": "user@gist.ac.kr",
    "name": "홍길동",
    "nickname": "새로운닉네임",
    "gender": "M"
  }
}
```

**Error Response (400 Bad Request - 매칭 진행 중):**
```json
{
  "success": false,
  "error": "매칭 진행 중에는 닉네임을 변경할 수 없습니다."
}
```

<br>

## Account Management API

### 1. 회원탈퇴 정보 조회

**Endpoint:** `GET /account/auth/withdraw`

**Description:** 회원탈퇴 시 삭제되는 정보와 주의사항을 조회합니다.

**Required Headers:**
- `Cookie`: Django session cookie (로그인 필요)

**Response (200 OK):**
```json
{
  "success": true,
  "message": "회원탈퇴 안내",
  "warning": "회원탈퇴 시 다음 데이터가 삭제됩니다.",
  "deleted_data": [
    "계정 정보 (이메일, 이름, 학번 등)",
    "매칭 프로필 정보",
    "설문 응답 데이터",
    "매칭 이력"
  ],
  "retention_period": "30일",
  "recovery_info": "탈퇴 후 30일 이내에 다시 로그인하면 계정을 복구할 수 있습니다.",
  "confirmation_required": "회원탈퇴"
}
```

<br>

### 2. 회원탈퇴 요청

**Endpoint:** `POST /account/auth/withdraw`

**Description:** 현재 로그인한 사용자의 계정을 비활성화합니다. 30일 이내 복구 가능합니다.

**Required Headers:**
- `Cookie`: Django session cookie (로그인 필요)

**Request Body:**
```json
{
  "confirmation": "회원탈퇴"
}
```

**Request Body Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| confirmation | string | Yes | 탈퇴 확인 문구 (정확히 "회원탈퇴"를 입력) |

**Response (200 OK):**
```json
{
  "success": true,
  "message": "회원탈퇴가 완료되었습니다.",
  "recovery_info": "30일 이내에 다시 로그인하면 계정을 복구할 수 있습니다."
}
```

**Error Response (400 Bad Request):**
```json
{
  "success": false,
  "error": "invalid_confirmation",
  "message": "탈퇴 확인 문구가 올바르지 않습니다. \"회원탈퇴\"를 정확히 입력해주세요."
}
```

<br>

### 3. 계정 복구 가능 여부 확인

**Endpoint:** `GET /account/auth/recovery`

**Description:** 비활성화된 계정의 복구 가능 여부를 확인합니다.

**Required Headers/Parameters:**
- `X-Recovery-Token` (헤더) 또는 `recovery_token` (쿼리 파라미터): 복구 토큰

**Response (200 OK):**
```json
{
  "success": true,
  "message": "계정 복구 안내",
  "user_email": "user@gist.ac.kr",
  "user_name": "홍길동",
  "deactivated_at": "2024-01-01T00:00:00Z",
  "remaining_days": 25,
  "recovery_info": "25일 이내에 복구하지 않으면 모든 데이터가 영구 삭제됩니다."
}
```

**Error Response (400 Bad Request - 복구 기간 만료):**
```json
{
  "success": false,
  "error": "recovery_expired",
  "message": "복구 기간(30일)이 만료되었습니다. 새로 가입해주세요."
}
```

<br>

### 4. 계정 복구 요청

**Endpoint:** `POST /account/auth/recovery`

**Description:** 비활성화된 계정을 복구합니다.

**Required Headers/Parameters:**
- `X-Recovery-Token` (헤더) 또는 `recovery_token` (쿼리/바디): 복구 토큰

**Request Body:**
```json
{
  "confirm_recovery": true
}
```

**Request Body Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| confirm_recovery | boolean | Yes | 복구 동의 여부 (true만 가능) |

**Response (200 OK):**
```json
{
  "success": true,
  "message": "계정이 복구되었습니다.",
  "user": {
    "user_id": "550e8400-e29b-41d4-a716-446655440000",
    "email": "user@gist.ac.kr",
    "name": "홍길동"
  }
}
```

<br>

---

<br>

# Match API

## Profile API

### 1. 프로필 상태 조회

**Endpoint:** `GET /match/profile/`

**Description:** 현재 로그인한 사용자의 프로필 작성 상태를 조회합니다.

**Required Headers:**
- `Cookie`: Django session cookie (로그인 필요)

**Response (200 OK - 프로필 완성):**
```json
{
  "success": true,
  "profile_status": 2,
  "match_status": 0,
  "property": {
    "nickname": "지스트매치",
    "student_id": 24,
    "gender": "M",
    "dorm_building": "G",
    "stay_period": 2,
    "is_smoker": false,
    "has_fridge": true,
    "mate_fridge": 1,
    "has_router": false,
    "mate_router": 0
  },
  "survey": {
    "scores": {...},
    "badges": [...]
  }
}
```

**Response (200 OK - 기본조건 미작성):**
```json
{
  "success": true,
  "profile_status": 0
}
```

**Response (200 OK - 설문 미작성):**
```json
{
  "success": true,
  "profile_status": 1
}
```

**Profile Status Values:**
- `0`: 기본조건 미작성
- `1`: 설문 미작성
- `2`: 프로필 완성

<br>

### 2. 기본조건 조회

**Endpoint:** `GET /match/profile/property`

**Description:** 현재 로그인한 사용자의 기본조건을 조회합니다.

**Required Headers:**
- `Cookie`: Django session cookie (로그인 필요)

**Response (200 OK):**
```json
{
  "success": true,
  "property": {
    "is_smoker": false,
    "dorm_building": "G",
    "stay_period": 2,
    "has_fridge": true,
    "mate_fridge": 1,
    "has_router": false,
    "mate_router": 0
  }
}
```

**Error Response (404 Not Found):**
```json
{
  "success": false,
  "error": "property_not_found",
  "message": "기본 조건이 아직 작성되지 않았습니다."
}
```

<br>

### 3. 기본조건 작성/수정

**Endpoint:** `POST /match/profile/property`

**Description:** 기본조건을 작성하거나 수정합니다. 매칭 진행 중에는 수정할 수 없습니다.

**Required Headers:**
- `Cookie`: Django session cookie (로그인 필요)

**Request Body:**
```json
{
  "is_smoker": false,
  "dorm_building": "G",
  "stay_period": 2,
  "has_fridge": true,
  "mate_fridge": 1,
  "has_router": false,
  "mate_router": 0
}
```

**Request Body Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| is_smoker | boolean | Yes | 흡연 여부 |
| dorm_building | string | Yes | 기숙사 동 (G, I, S, T, A 중 하나) |
| stay_period | integer | Yes | 최소 입주 기간 (1~3 학기) |
| has_fridge | boolean | Yes | 냉장고 보유 여부 |
| mate_fridge | integer | Yes | 룸메이트 냉장고 선호도 (0: 상관없음, 1: 선호, 2: 비선호) |
| has_router | boolean | Yes | 공유기 보유 여부 |
| mate_router | integer | Yes | 룸메이트 공유기 선호도 (0: 상관없음, 1: 선호, 2: 비선호) |

**Response (201 Created):**
```json
{
  "success": true,
  "message": "기본 조건이 저장되었습니다."
}
```

**Error Response (400 Bad Request - 매칭 진행 중):**
```json
{
  "success": false,
  "error": "matching_in_progress",
  "message": "매칭 진행 중에는 프로필을 수정할 수 없습니다."
}
```

<br>

### 4. 설문 조회

**Endpoint:** `GET /match/profile/survey`

**Description:** 현재 로그인한 사용자의 설문 응답을 조회합니다.

**Required Headers:**
- `Cookie`: Django session cookie (로그인 필요)

**Response (200 OK):**
```json
{
  "success": true,
  "survey": {
    "surveys": {...},
    "weights": {...},
    "scores": {...},
    "badges": [...]
  }
}
```

**Error Response (404 Not Found):**
```json
{
  "success": false,
  "error": "survey_not_found",
  "message": "설문이 아직 작성되지 않았습니다."
}
```

<br>

### 5. 설문 작성/수정

**Endpoint:** `POST /match/profile/survey`

**Description:** 설문을 작성하거나 수정합니다. 매칭 진행 중에는 수정할 수 없습니다.

**Required Headers:**
- `Cookie`: Django session cookie (로그인 필요)

**Request Body:**
```json
{
  "surveys": {
    "time_1": 3,
    "time_2": 4,
    "time_3": 2,
    "time_4": 5,
    "clean_1": 4,
    "clean_2": 3,
    "clean_3": 5,
    "clean_4": 2,
    "habit_1": 3,
    "habit_2": 4,
    "habit_3": 3,
    "habit_4": 2,
    "social_1": 4,
    "social_2": 3,
    "social_3": 5,
    "social_4": 4,
    "social_5": 3,
    "etc_1": 2,
    "etc_2": 4
  },
  "weights": {
    "time_1": 1.0,
    "time_2": 1.5,
    "time_3": 0.5,
    "time_4": 1.0,
    "clean_1": 1.5,
    "clean_2": 1.0,
    "clean_3": 1.5,
    "clean_4": 0.5,
    "habit_1": 1.0,
    "habit_2": 1.0,
    "habit_3": 0.5,
    "habit_4": 1.0,
    "social_1": 1.5,
    "social_2": 1.0,
    "social_3": 1.0,
    "social_4": 0.5,
    "social_5": 1.0,
    "etc_1": 0.5,
    "etc_2": 1.0
  }
}
```

**Request Body Parameters:**
| Name | Type | Required | Description |
|------|------|----------|-------------|
| surveys | object | Yes | 설문 응답 데이터 (각 항목은 1~5 사이 정수) |
| surveys.time_1~4 | integer | Yes | 시간 관련 설문 (1~5) |
| surveys.clean_1~4 | integer | Yes | 청결 관련 설문 (1~5) |
| surveys.habit_1~4 | integer | Yes | 습관 관련 설문 (1~5) |
| surveys.social_1~5 | integer | Yes | 사교성 관련 설문 (1~5) |
| surveys.etc_1~2 | integer | Yes | 기타 설문 (1~5) |
| weights | object | Yes | 각 설문 항목의 가중치 (0.5, 1.0, 1.5 중 하나) |
| weights.time_1~4 | number | Yes | 시간 관련 가중치 (0.5, 1.0, 1.5) |
| weights.clean_1~4 | number | Yes | 청결 관련 가중치 (0.5, 1.0, 1.5) |
| weights.habit_1~4 | number | Yes | 습관 관련 가중치 (0.5, 1.0, 1.5) |
| weights.social_1~5 | number | Yes | 사교성 관련 가중치 (0.5, 1.0, 1.5) |
| weights.etc_1~2 | number | Yes | 기타 가중치 (0.5, 1.0, 1.5) |

**Response (201 Created):**
```json
{
  "success": true,
  "message": "설문이 저장되었습니다."
}
```

**Error Response (400 Bad Request - 매칭 진행 중):**
```json
{
  "success": false,
  "error": "matching_in_progress",
  "message": "매칭 진행 중에는 프로필을 수정할 수 없습니다."
}
```

<br>

## Matching API

### 1. 현재 매칭 상태 조회

**Endpoint:** `GET /match/matching/`

**Description:** 현재 로그인한 사용자의 매칭 상태를 조회합니다.

**Required Headers:**
- `Cookie`: Django session cookie (로그인 필요)

**Response (200 OK):**
```json
{
  "success": true,
  "match_status": 0
}
```

**Match Status 값에 따른 의미:**
- `0`: 매칭 시작 전
- `1`: 대기열 등록됨
- `2`: 임시 매칭됨 (상대 확인 필요)
- `3`: 내가 수락함 (상대 응답 대기)
- `4`: 둘 다 수락 (매칭 확정)
- `5`: 상대가 거절함
- `6`: 상대가 재매칭함
- `9`: 매칭 만료

**Error Response (404 Not Found - 프로필 미작성):**
```json
{
  "success": false,
  "error": "profile_not_found",
  "message": "프로필을 먼저 작성해주세요."
}
```

<br>

### 2. 매칭 시작 (대기열 등록)

**Endpoint:** `POST /match/matching/start`

**Description:** 매칭을 시작하고 대기열에 등록합니다.

**Required Headers:**
- `Cookie`: Django session cookie (로그인 필요)

**Response (200 OK):**
```json
{
  "success": true,
  "match_status": 1
}
```

**Error Response (400 Bad Request - 프로필 미작성):**
```json
{
  "success": false,
  "error": "prerequisite: profile",
  "message": "프로필과 설문을 먼저 완성해주세요."
}
```

**Error Response (400 Bad Request - 이미 매칭 진행 중):**
```json
{
  "success": false,
  "error": "invalid_status",
  "message": "이미 매칭이 진행 중입니다.",
  "match_status": 2
}
```

<br>

### 3. 매칭 취소

**Endpoint:** `POST /match/matching/cancel`

**Description:** 대기열에서 빠지거나 매칭을 취소합니다. 매칭 상태 1, 2, 3에서만 가능합니다.

**Required Headers:**
- `Cookie`: Django session cookie (로그인 필요)

**Response (200 OK):**
```json
{
  "success": true,
  "match_status": 0
}
```

**Error Response (400 Bad Request - 잘못된 상태):**
```json
{
  "success": false,
  "error": "invalid_status",
  "message": "현재 상태에서는 취소할 수 없습니다.",
  "match_status": 4
}
```

<br>

### 4. 매칭 결과 상세 조회

**Endpoint:** `GET /match/matching/result`

**Description:** 매칭된 상대방의 프로필 정보를 조회합니다.

**Required Headers:**
- `Cookie`: Django session cookie (로그인 필요)

**Response (200 OK):**
```json
{
  "success": true,
  "match_status": 2,
  "match_id": 123,
  "compatibility_score": 85.5,
  "partner": {
    "property": {
      "nickname": "룸메이트짱",
      "student_id": 24,
      "gender": "F",
      "is_smoker": false,
      "dorm_building": "G",
      "stay_period": 2,
      "has_fridge": false,
      "mate_fridge": 1,
      "has_router": true,
      "mate_router": 1
    },
    "survey": {
      "scores": {...},
      "badges": [...]
    }
  }
}
```

**Error Response (404 Not Found):**
```json
{
  "success": false,
  "error": "match_history_not_found",
  "message": "매칭 결과를 찾을 수 없습니다."
}
```

<br>

### 5. 매칭 수락

**Endpoint:** `POST /match/matching/agree`

**Description:** 매칭된 상대를 수락합니다.

**Required Headers:**
- `Cookie`: Django session cookie (로그인 필요)

**Response (200 OK - 내가 먼저 수락):**
```json
{
  "success": true,
  "match_status": 3
}
```

**Response (200 OK - 상대도 수락하여 매칭 확정):**
```json
{
  "success": true,
  "match_status": 4
}
```

**Error Response (400 Bad Request):**
```json
{
  "success": false,
  "error": "invalid_status",
  "message": "현재 상태에서는 수락할 수 없습니다.",
  "match_status": 1
}
```

<br>

### 6. 매칭 거절

**Endpoint:** `POST /match/matching/reject`

**Description:** 매칭된 상대를 거절합니다. cancel과 동일하게 동작합니다.

**Required Headers:**
- `Cookie`: Django session cookie (로그인 필요)

**Response (200 OK):**
```json
{
  "success": true,
  "match_status": 0
}
```

**Error Response (400 Bad Request):**
```json
{
  "success": false,
  "error": "invalid_status",
  "message": "현재 상태에서는 취소할 수 없습니다.",
  "match_status": 4
}
```

<br>

### 7. 상대방 연락처 조회

**Endpoint:** `GET /match/matching/contact`

**Description:** 매칭이 확정된 상대방의 연락처를 조회합니다.

**Required Headers:**
- `Cookie`: Django session cookie (로그인 필요)

**Response (200 OK):**
```json
{
  "success": true,
  "match_status": 4,
  "partner": {
    "name": "김지스트",
    "phone": "010-1234-5678",
    "gender": "F",
    "student_id": "24"
  }
}
```

**Error Response (400 Bad Request - 매칭 미확정):**
```json
{
  "success": false,
  "error": "invalid_status",
  "message": "현재 상태에서는 연락처를 조회할 수 없습니다.",
  "match_status": 2
}
```

<br>

### 8. 재매칭 요청

**Endpoint:** `POST /match/matching/rematch`

**Description:** 현재 매칭을 취소하고 재매칭을 요청합니다. 매칭 상태 4, 5, 6, 9에서만 가능합니다.

**Required Headers:**
- `Cookie`: Django session cookie (로그인 필요)

**Response (200 OK):**
```json
{
  "success": true,
  "match_status": 0
}
```

**Error Response (400 Bad Request):**
```json
{
  "success": false,
  "error": "invalid_status",
  "message": "현재 상태에서는 재매칭할 수 없습니다.",
  "match_status": 2
}
```

<br>

## 인증 방식

G-Match API는 다음 인증 방식을 사용합니다:

### 1. Session-based Authentication (메인)
- Django Session Cookie를 사용한 인증
- OIDC 로그인 후 세션 생성
- Cookie: `sessionid=...` (HttpOnly, Secure, SameSite=Lax)

### 2. Registration Token (회원가입 플로우)
- 회원가입 중 단계별 인증에 사용
- Header: `X-Registration-Token: ...`
- Cookie: `reg_sid=...` (30분 유효)

### 3. Recovery Token (계정 복구)
- 계정 복구 시 사용하는 서명된 토큰
- Header: `X-Recovery-Token: ...` 또는 Query: `?recovery_token=...`
- 30분 유효

<br>

## Error Codes

| Error Code | Description |
|------------|-------------|
| `Authentication required` | 로그인이 필요한 요청 |
| `Invalid or expired session` | 세션이 만료되었거나 유효하지 않음 |
| `Agreement required` | 약관 동의가 필요함 |
| `invalid_confirmation` | 확인 문구가 올바르지 않음 |
| `profile_not_found` | 프로필이 작성되지 않음 |
| `property_not_found` | 기본조건이 작성되지 않음 |
| `survey_not_found` | 설문이 작성되지 않음 |
| `matching_in_progress` | 매칭 진행 중이어서 작업 불가 |
| `match_history_not_found` | 매칭 기록을 찾을 수 없음 |
| `invalid_status` | 현재 상태에서 요청한 작업을 수행할 수 없음 |
| `prerequisite:profile` | 프로필 작성이 선행되어야 함 |
| `recovery_expired` | 복구 기간이 만료됨 |
| `account_expired` | 계정 삭제 후 재가입 필요 |

<br>

## Status Codes

| HTTP Status Code | Description |
|------------------|-------------|
| 200 OK | 요청 성공 |
| 201 Created | 리소스 생성 성공 |
| 302 Found | 리다이렉트 |
| 400 Bad Request | 잘못된 요청 |
| 401 Unauthorized | 인증 필요 또는 인증 실패 |
| 404 Not Found | 리소스를 찾을 수 없음 |
| 410 Gone | 더 이상 사용되지 않는 API |
| 500 Internal Server Error | 서버 오류 |

<br>

## 회원가입 플로우

```
1. GET /account/auth/oidc/login
   → GIST IdP 로그인 페이지로 리다이렉트

2. GIST IdP 인증 완료
   → GET /account/auth/oidc/callback (자동)
   → 신규 사용자: registration_token + reg_sid 쿠키 발급

3. POST /account/auth/registration/agree
   Header: X-Registration-Token
   Cookie: reg_sid
   Body: { "terms_of_service": true, "privacy_policy": true }
   → 새로운 registration_token 발급

4. POST /account/auth/registration/basic-info
   Header: X-Registration-Token (step 3에서 받은 토큰)
   Cookie: reg_sid
   Body: { "gender": "M", "nickname": "닉네임" }
   → 회원가입 완료, 세션 로그인
```

<br>

## 매칭 플로우

```
1. 프로필 작성
   POST /match/profile/property → 기본조건 작성
   POST /match/profile/survey → 설문 작성

2. 매칭 시작
   POST /match/matching/start → 대기열 등록

3. 매칭 완료 (서버에서 자동 처리)
   GET /match/matching/ → match_status: 2 확인
   GET /match/matching/result → 상대방 프로필 조회

4-A. 매칭 수락
   POST /match/matching/agree
   → 상대도 수락 시: match_status: 4 (확정)
   → 상대 대기 중: match_status: 3

4-B. 매칭 거절
   POST /match/matching/reject → 매칭 취소

5. 연락처 조회 (매칭 확정 후)
   GET /match/matching/contact → 상대방 실명, 전화번호 조회

6. 재매칭 (선택)
   POST /match/matching/rematch → 새로운 매칭 시작
```

<br>

## Notes

- 모든 날짜/시간은 ISO 8601 형식 (UTC)으로 반환됩니다
- 모든 API는 JSON 형식으로 요청/응답합니다
- CORS는 프론트엔드 도메인에 대해서만 허용됩니다
- API 버전은 URL에 명시됩니다 (현재: v1alpha1)
- GIST IdP OIDC만 지원하며, 기존 Kakao/Naver OAuth는 deprecated 되었습니다
