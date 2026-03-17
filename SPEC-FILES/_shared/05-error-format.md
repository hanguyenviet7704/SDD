# NihonMart — Error Format

> Document: SDD-NM-2025-SHARED-05  
> Version: v2.0  
> Updated: 2025-03-17

---

## 1. Error Response Format

All API errors must return the same unified format:

```json
{
  "status": "error",
  "code": 400,
  "error": {
    "code": "REQUIRED_FIELD",
    "message": "This field is required",
    "details": [
      {
        "field": "email",
        "message": "Invalid email format",
        "code": "VAL_INVALID_FORMAT"
      }
    ],
    "traceId": "req-abc123-xyz789"
  }
}
```

## 2. Success Response Format

```json
{
  "status": "success",
  "code": 200,
  "data": { ... },
  "meta": {
    "page": 1,
    "limit": 10,
    "total": 156
  }
}
```

## 3. HTTP Status Code Usage

| Status | Meaning | When to Use |
|---|---|---|
| `200` | OK | Successful GET, PUT, PATCH |
| `201` | Created | Successfully created resource via POST |
| `202` | Accepted | Async job queued (e.g., SAP sync, report generation) |
| `204` | No Content | Successful DELETE |
| `400` | Bad Request | Validation failure, malformed request body |
| `401` | Unauthorized | Expired token, not logged in |
| `403` | Forbidden | Insufficient permissions (wrong role) |
| `404` | Not Found | Resource does not exist |
| `409` | Conflict | Duplicate (email already exists, coupon already used) |
| `422` | Unprocessable Entity | Business logic failure (out of stock, cannot cancel) |
| `429` | Too Many Requests | Rate limit exceeded |
| `500` | Internal Server Error | Unexpected system error |
| `503` | Service Unavailable | External API down (SAP, PayPay, Yamato) or maintenance |

## 4. Error Code Registry

### 4.1 Authentication Errors (AUTH_*)

| Error Code | HTTP | Message (JP) | Message (EN) |
|---|---|---|---|
| `AUTH_INVALID_CREDENTIALS` | 401 | メールアドレスまたはパスワードが正しくありません | Invalid email or password |
| `AUTH_TOKEN_EXPIRED` | 401 | セッションが期限切れです。再度ログインしてください | Session expired. Please login again |
| `AUTH_ACCOUNT_LOCKED` | 403 | アカウントがロックされています。15分後にお試しください | Account locked. Try again in 15 minutes |
| `AUTH_OTP_INVALID` | 400 | 確認コードが正しくありません | Invalid verification code |
| `AUTH_OTP_EXPIRED` | 400 | 確認コードの有効期限が切れています | Verification code has expired |
| `AUTH_EMAIL_TAKEN` | 409 | このメールアドレスは既に登録されています | Email already registered |
| `AUTH_FORBIDDEN` | 403 | この操作を行う権限がありません | You do not have permission |

### 4.2 Validation Errors (VAL_* / REQUIRED_FIELD)

| Error Code | HTTP | Message (JP) | Message (EN) |
|---|---|---|---|
| `REQUIRED_FIELD` | 400 | 必須項目です | This field is required |
| `VAL_INVALID_FORMAT` | 400 | 形式が正しくありません | Invalid format |
| `VAL_TOO_LONG` | 400 | 文字数を超えています | Exceeds maximum length |
| `VAL_TOO_SHORT` | 400 | 文字数が不足しています | Below minimum length |
| `VAL_OUT_OF_RANGE` | 400 | 許容範囲外の値です | Value out of allowed range |
| `VAL_MISMATCH` | 400 | 値が一致しません | Values do not match |
| `VAL_FUTURE_DATE` | 400 | 未来の日付は使用できません | Future date not allowed |
| `VAL_DATE_RANGE` | 400 | 日付範囲が無効です | Invalid date range |
| `VAL_FILE_TOO_LARGE` | 400 | ファイルサイズが大きすぎます | File size too large |
| `VAL_FILE_TYPE` | 400 | サポートされていないファイル形式です | Unsupported file type |
| `VAL_FILE_COUNT` | 400 | ファイル数が多すぎます | Too many files |
| `VAL_IMPORT_FORMAT` | 400 | インポートファイルの形式が不正です | Invalid import file format |

### 4.3 Cart Errors (CART_*)

| Error Code | HTTP | Message (JP) | Message (EN) |
|---|---|---|---|
| `CART_ITEM_OUT_OF_STOCK` | 422 | この商品は在庫切れです | This product is out of stock |
| `CART_EMPTY` | 422 | カートが空です | Cart is empty |
| `CART_MAX_ITEMS` | 422 | カートの上限に達しました | Cart item limit reached |

### 4.4 Product Errors (PRODUCT_*)

| Error Code | HTTP | Message (JP) | Message (EN) |
|---|---|---|---|
| `PRODUCT_NOT_FOUND` | 404 | 商品が見つかりません | Product not found |
| `PRODUCT_SKU_DUPLICATE` | 409 | このSKUは既に存在します | SKU already exists |
| `PRODUCT_IN_USE` | 422 | この商品は使用中です | Product is in use |

### 4.5 Order Errors (ORDER_*)

| Error Code | HTTP | Message (JP) | Message (EN) |
|---|---|---|---|
| `ORDER_CANCEL_NOT_ALLOWED` | 422 | この注文はキャンセルできません | Cannot cancel this order |
| `ORDER_CANCEL_TIMEOUT` | 422 | キャンセル可能な時間を過ぎています | Cancel window has expired |
| `ORDER_RETURN_NOT_ALLOWED` | 422 | この注文は返品できません | Cannot return this order |
| `ORDER_RETURN_EXPIRED` | 422 | 返品可能な期間を過ぎています | Return period has expired |
| `ORDER_RETURN_DUPLICATE` | 409 | 返品リクエストは既に提出されています | Return already requested |
| `ORDER_INVALID_TRANSITION` | 400 | 無効なステータス変更です | Invalid status transition |
| `ORDER_DUPLICATE` | 409 | 注文が重複しています | Duplicate order submission |
| `INVOICE_NOT_AVAILABLE` | 422 | 請求書はまだ利用できません | Invoice not yet available |
| `RETURN_NOT_PENDING` | 422 | 返品リクエストは保留中ではありません | Return request not pending |
| `EXPORT_TOO_LARGE` | 422 | エクスポートデータが大きすぎます | Export data too large |

### 4.6 Payment Errors (PAY_* / PAYMENT_* / REFUND_*)

| Error Code | HTTP | Message (JP) | Message (EN) |
|---|---|---|---|
| `PAYMENT_ALREADY_CONFIRMED` | 409 | この支払いは既に確認済みです | Payment already confirmed |
| `REFUND_NOT_ALLOWED` | 422 | この支払いは返金できません | Refund not allowed for this payment |
| `REFUND_EXCEEDS_AMOUNT` | 400 | 返金額が支払い額を超えています | Refund exceeds original payment |

### 4.7 Coupon Errors (COUPON_*)

| Error Code | HTTP | Message (JP) | Message (EN) |
|---|---|---|---|
| `COUPON_INVALID` | 400 | クーポンコードが無効です | Invalid coupon code |
| `COUPON_EXPIRED` | 400 | このクーポンの有効期限が切れています | This coupon has expired |
| `COUPON_NOT_STARTED` | 400 | このクーポンはまだ利用開始前です | This coupon is not yet active |
| `COUPON_MAX_USES` | 400 | このクーポンの利用上限に達しています | Coupon usage limit reached |
| `COUPON_ALREADY_USED` | 400 | このクーポンは使用済みです | This coupon has already been used |
| `COUPON_MIN_ORDER` | 400 | 最低注文金額に達していません | Minimum order value not met |
| `COUPON_CODE_DUPLICATE` | 409 | このクーポンコードは既に存在します | Coupon code already exists |
| `COUPON_CODE_IMMUTABLE` | 400 | クーポンコードは変更できません | Coupon code cannot be changed |

### 4.8 Review Errors (REVIEW_*)

| Error Code | HTTP | Message (JP) | Message (EN) |
|---|---|---|---|
| `REVIEW_DUPLICATE` | 409 | この商品のレビューは既に投稿済みです | Already reviewed this product |
| `REVIEW_ORDER_NOT_DELIVERED` | 422 | 配達完了後にレビューできます | Can review after delivery |
| `REVIEW_TOO_EARLY` | 422 | 配達後24時間経ってからレビューしてください | Please wait 24h after delivery |
| `REVIEW_TOO_LATE` | 422 | レビュー期限が過ぎました（90日間） | Review window expired (90 days) |
| `REVIEW_ALREADY_REPLIED` | 409 | このレビューには既に返信済みです | Already replied to this review |
| `REPORT_DUPLICATE` | 409 | このレビューは既に報告済みです | Already reported this review |

### 4.9 User / Account Errors

| Error Code | HTTP | Message (JP) | Message (EN) |
|---|---|---|---|
| `ACCOUNT_HAS_ACTIVE_ORDERS` | 422 | アクティブな注文があるため削除できません | Cannot delete — active orders exist |
| `ADDRESS_LIMIT` | 422 | 住所は最大10件までです | Maximum 10 addresses |
| `WISHLIST_DUPLICATE` | 409 | 既にウィッシュリストに入っています | Already in wishlist |
| `WISHLIST_LIMIT` | 422 | ウィッシュリストは最大50件までです | Maximum 50 wishlist items |
| `USER_SELF_ROLE_CHANGE` | 400 | 自分のロールは変更できません | Cannot change your own role |
| `USER_SELF_SUSPEND` | 400 | 自分を停止することはできません | Cannot suspend yourself |
| `USER_ALREADY_SUSPENDED` | 422 | このユーザーは既に停止されています | User already suspended |
| `USER_NOT_SUSPENDED` | 422 | このユーザーは停止されていません | User is not suspended |

### 4.10 Shipping Errors (SHIPPING_*)

| Error Code | HTTP | Message (JP) | Message (EN) |
|---|---|---|---|
| `SHIPPING_WEIGHT_EXCEEDED` | 422 | 配送可能な重量を超えています | Shipping weight limit exceeded |
| `SHIPPING_REGION_NOT_SUPPORTED` | 422 | この地域への配送はできません | Region not serviceable |
| `TRACKING_DUPLICATE` | 409 | この追跡番号は既に使用されています | Tracking number already used |
| `INVALID_STATUS` | 422 | 現在のステータスでは操作できません | Invalid status for this operation |

### 4.11 CMS Errors

| Error Code | HTTP | Message (JP) | Message (EN) |
|---|---|---|---|
| `PAGE_SLUG_DUPLICATE` | 409 | このスラッグは既に使用されています | Page slug already exists |
| `BANNER_LIMIT` | 422 | バナーの上限に達しました | Maximum banners reached |
| `BANNER_IDS_MISMATCH` | 400 | バナーIDが一致しません | Banner IDs mismatch |

### 4.12 System Errors (SYS_*)

| Error Code | HTTP | Message (JP) | Message (EN) |
|---|---|---|---|
| `INTERNAL_ERROR` | 500 | システムエラーが発生しました | An internal error occurred |
| `SYS_RATE_LIMIT` | 429 | リクエスト回数の上限に達しました | Too many requests |
| `SYS_MAINTENANCE` | 503 | メンテナンス中です | System is under maintenance |
| `SYS_ES_UNAVAILABLE` | 503 | 検索サービスが利用できません | Search service unavailable |
| `SYS_SAP_UNAVAILABLE` | 503 | 在庫サービスが利用できません | Inventory service unavailable |
| `SYS_CARRIER_UNAVAILABLE` | 503 | 配送サービスが利用できません | Shipping service unavailable |
| `SYS_PAYMENT_UNAVAILABLE` | 503 | 決済サービスが利用できません | Payment service unavailable |
| `SYS_RATE_UNAVAILABLE` | 503 | 為替レートが利用できません | Exchange rate unavailable |

### 4.13 Generic Errors

| Error Code | HTTP | Message (JP) | Message (EN) |
|---|---|---|---|
| `UNAUTHORIZED` | 401 | 認証が必要です | Authentication required |
| `FORBIDDEN` | 403 | アクセス権限がありません | Access denied |
| `NOT_FOUND` | 404 | リソースが見つかりません | Resource not found |

---

## 5. Localization Rules

- Error messages returned based on `Accept-Language` header
- If no header → default to `ja` (Japanese)
- Locale chain: user.locale → Accept-Language → `ja`
- Frontend NEVER shows raw error codes to end users — always use localized messages
- `traceId` is for log lookup, never displayed to end users
