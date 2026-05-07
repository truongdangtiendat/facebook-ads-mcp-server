---
name: fb-ads
description: >
  Use this skill for ANY Facebook Ads task via the Marketing API — campaign creation,
  audience management, creative upload, insights, copy/duplicate, retargeting setup.

  Trigger on phrases related to:

  CAMPAIGN & ADSET:
  "tạo campaign", "tạo campaign facebook", "create fb ads", "create facebook campaign",
  "chạy quảng cáo", "chạy ads", "chạy facebook ads", "run facebook ads",
  "tạo adset", "tạo ad", "tạo quảng cáo", "set up fb campaign",
  "tạo campaign engagement", "tạo campaign traffic", "tạo campaign app install",
  "tạo campaign awareness", "tạo campaign conversion", "tạo campaign retarget",
  "boost post", "chạy post", "push bài viết", "chạy bài", "boost bài",
  "chạy app install", "chạy retarget", "chạy traffic", "chạy engagement",
  "copy campaign", "duplicate campaign", "nhân bản campaign", "copy adset",

  AUDIENCE:
  "tạo audience", "tạo custom audience", "tạo lookalike", "tạo retarget audience",
  "tạo website audience", "tạo app audience", "create audience", "build audience",
  "upload audience", "tạo danh sách khách hàng",

  CREATIVE & UPLOAD:
  "upload video quảng cáo", "upload ảnh quảng cáo", "tạo creative",
  "upload creative", "tạo ad creative", "chuẩn bị creative",

  MANAGEMENT & INSIGHTS:
  "xem campaign", "list campaign", "xem adset", "list adset",
  "xem insights", "kiểm tra performance", "thống kê campaign", "xem spending",
  "xem kết quả ads", "báo cáo facebook ads", "check ads performance",
  "update campaign", "update adset", "tắt campaign", "pause campaign",
  "tạo pixel", "tạo custom conversion",

  ACCOUNT HINTS:
  "chotot_growth", "chotot_gds", "chotot_veh", "chotot_job", "chotot_pty",
  "act_217167486615130", "act_580810746219950",
  "facebook marketing api", "marketing api", "fb mcp".
version: "1.3"
status: active
owner: "@dattruong-mkt"
group: "Community"
updated: "2026-05-01"
---

# FB Ads

> Mọi tác vụ Facebook Ads qua Marketing API v25.0. Đọc Known Data Cache trước — không hỏi lại những gì đã biết.

---

## Known Data Cache

### Ad Accounts
| Name | act_id | Vertical |
|---|---|---|
| Chotot_growth_sgd | `YOUR_AD_ACCOUNT_ID` | Growth / general (**default**) · BIZ `YOUR_BM_ID` |
| Chotot_gds_c2c_sgd | `YOUR_AD_ACCOUNT_ID` | C2C General goods |
| Chotot_veh_sgd | `YOUR_AD_ACCOUNT_ID` | Xe (ô tô / xe máy) |
| Chotot_gds_elt_sgd | `YOUR_AD_ACCOUNT_ID` | Electronics (phone, laptop) |
| Chotot_job_branding_sgd | `YOUR_AD_ACCOUNT_ID` | Job branding |
| Chotot_pty_app | `YOUR_AD_ACCOUNT_ID` | Property app installs |

### Pages
| Page | ID |
|---|---|
| Chợ Tốt (main) | `YOUR_PAGE_ID` |
| Nhà Tốt | `YOUR_PAGE_ID` |

### App & Pixels
| Asset | ID | Ghi chú |
|---|---|---|
| App (com.chotot.vn Android) | `YOUR_APP_ID` | Dùng trong `promoted_object.application_id` |
| Pixel www.chotot.com | `YOUR_PIXEL_ID` | **Primary** — dùng trong tracking_specs |
| Pixel www.nhatot.com | `YOUR_PIXEL_ID` | |
| Pixel www.vieclamtot.com | `YOUR_PIXEL_ID` | |

### Interest IDs (v25.0 validated)
| Interest | ID | Audience |
|---|---|---|
| Điện thoại di động | `6002971085794` | ~1B |
| Điện thoại thông minh | `6003289911338` | ~900M |

> Interest mới → `search_targeting_interests(query)`

### Geo Keys (numeric — v25.0)
| Location | Dùng trong targeting |
|---|---|
| TP.HCM | `{"cities": [{"key": "2590531"}]}` |
| Toàn Việt Nam | `{"countries": ["VN"]}` |
| Tỉnh/TP khác | `search_geo_locations(query, ["city"])` → lấy `key` |

### Custom Audiences có sẵn (act_217167486615130)
| Tên | ID | Type | Size |
|---|---|---|---|
| visited_web_chotot_l30d | `YOUR_AUDIENCE_ID` | WEBSITE | SIZE |
| visited_web_oto_l30d | `YOUR_AUDIENCE_ID` | WEBSITE | SIZE |
| open_app_l60d | `YOUR_AUDIENCE_ID` | APP | SIZE |
| veh_mc_emc_visit_web_90d | `YOUR_AUDIENCE_ID` | WEBSITE | SIZE |
| total_visited /dang-tin_90d | `YOUR_AUDIENCE_ID` | WEBSITE | SIZE |

> List đầy đủ: `get_audiences(act_id)` · Custom audience targeting: `"custom_audiences": [{"id": "..."}]`

> ⚠️ **ENGAGEMENT audience tạo mới qua API v25.0 bị lỗi 2654** (invalid event name) — dùng audiences có sẵn ở trên thay thế, hoặc tạo thủ công trong Ads Manager rồi lấy ID.

### Custom Conversions active ()
| Tên | ID | Event type | Rule |
|---|---|---|---|
| Adview | `YOUR_CONVERSION_ID` | CONTENT_VIEW | URL contains `.htm` (listing page) |
| load_checkout_topup | `YOUR_CONVERSION_ID` | ADD_TO_CART | URL contains `checkout/topup` |
| load_checkout_result | `YOUR_CONVERSION_ID` | OTHER | URL contains `checkout/result` |
| ad_insertion_complete | `YOUR_CONVERSION_ID` | OTHER | event `ad_insertion_complete` (seller posts ad) |

---

## Compatibility Matrix

> **Thực tế:** billing_event luôn là `IMPRESSIONS` — không dùng CPC/LINK_CLICKS billing.

| Objective | optimization_goal | billing_event | destination_type | attribution_spec |
|---|---|---|---|---|
| OUTCOME_ENGAGEMENT | POST_ENGAGEMENT | IMPRESSIONS | ON_POST / ON_PAGE / ON_VIDEO | omit |
| OUTCOME_ENGAGEMENT | PAGE_LIKES | IMPRESSIONS | ON_PAGE | omit |
| OUTCOME_TRAFFIC | LINK_CLICKS | IMPRESSIONS | UNDEFINED (omit) | CLICK_THROUGH 1d |
| OUTCOME_TRAFFIC | LANDING_PAGE_VIEWS | IMPRESSIONS | UNDEFINED (omit) | CLICK_THROUGH 7d |
| OUTCOME_AWARENESS | REACH | IMPRESSIONS | — | omit |
| OUTCOME_LEADS | LEAD_GENERATION | IMPRESSIONS | ON_POST | omit |
| OUTCOME_APP_PROMOTION | APP_INSTALLS | IMPRESSIONS | — | **CLICK_THROUGH 1d ONLY** ← 7d sẽ lỗi |
| OUTCOME_APP_PROMOTION | OFFSITE_CONVERSIONS | IMPRESSIONS | UNDEFINED ← app re-engagement | CLICK_THROUGH 7d |
| OUTCOME_SALES | OFFSITE_CONVERSIONS | IMPRESSIONS | UNDEFINED | CLICK_THROUGH 7d |

---

## Budget Pattern (mặc định: CBO)

**Mặc định dùng CBO** (campaign-level budget) trừ khi user chỉ định khác.

| Pattern | Khi nào dùng | Setup |
|---|---|---|
| **CBO — daily** *(default)* | Chạy ongoing, không có end date | `campaign.daily_budget` + `bid_strategy`; adset không có budget |
| **CBO — lifetime** | User nói ngân sách tổng / có ngày kết thúc rõ | `campaign.lifetime_budget` + `start_time` + `stop_time`; adset không có budget |
| **Adset-level budget** | User muốn kiểm soát budget riêng từng adset | Campaign **không có** `daily_budget`; mỗi adset có `daily_budget` hoặc `lifetime_budget` riêng |

```
CBO:              Campaign: budget + bid_strategy
                    └── Adset: optimization_goal + targeting (không có budget)

Adset budget:     Campaign: objective + bid_strategy (không có budget)
                    └── Adset: budget + optimization_goal + targeting
```

Budget cents: `SGD 10 = 1000`, `VND 100k = 100000`

> **Giới hạn an toàn:** `daily_budget` tối đa **SGD 20 (= 2000 cents)** · `lifetime_budget` tối đa **SGD 200 (= 20000 cents)**.
> Nếu user yêu cầu cao hơn → tạo campaign với giá trị tối đa, báo user vào Ads Manager để chỉnh thủ công.

> **Survey hint:** nếu user nói "chạy từ ngày X đến ngày Y" → dùng `lifetime_budget`; nếu không có end date → `daily_budget`.

> **Trạng thái mặc định:** Campaign, adset, ad luôn tạo với `status: PAUSED`. User cần vào Ads Manager để active thủ công trước khi ad chạy thật.

---

## Audience Creation

> Khi user yêu cầu tạo audience mới — lookup cache trước, chỉ tạo mới khi thực sự chưa có.
> Tool: `create_custom_audience(act_id, name, subtype, rule, retention_days)`

### Loại audience & prerequisites

| Type | Use case | Prerequisites | API (v25.0) |
|---|---|---|---|
| APP | App install / open / in-app event | app_id trong cache (`YOUR_ID`) | ✅ |
| WEBSITE | Pixel visitors / event-based | pixel_id trong cache (3 pixels) | ✅ |
| CUSTOM | CRM upload (email / phone) | TOS accepted (đã xong) | ✅ |
| ENGAGEMENT | Page engagers, video viewers | — | ❌ Broken (error 2654) → tạo thủ công trong Ads Manager |
| LOOKALIKE | Similar users | Source audience ≥ 100 users | ✅ via `create_lookalike_audience` |

> ⚠️ **ENGAGEMENT:** Khi user yêu cầu audience "người đã xem video" / "người đã engage page" → trả lời: *"Loại audience này hiện không tạo được qua API. Vui lòng tạo thủ công trong Ads Manager, sau đó báo ID để tôi dùng."*

### Rule templates

**APP — app install (retention N ngày)**
```json
{
  "inclusions": {"operator": "or", "rules": [{
    "event_sources": [{"id": "YOUR_EVENT_SOURCE_ID", "type": "app"}],
    "retention_seconds": <N × 86400>,
    "filter": {"operator": "and", "filters": [
      {"field": "event", "operator": "=", "value": "MOBILE_APP_INSTALL"}
    ]}
  }]}
}
```

**APP — app open / session (fb_mobile_activate_app)**
```json
{
  "inclusions": {"operator": "or", "rules": [{
    "event_sources": [{"id": "YOUR_EVENT_SOURCE_ID", "type": "app"}],
    "retention_seconds": <N × 86400>,
    "filter": {"operator": "and", "filters": [
      {"field": "event", "operator": "=", "value": "fb_mobile_activate_app"}
    ]}
  }]}
}
```

**WEBSITE — visitors of a domain**
```json
{
  "inclusions": {"operator": "or", "rules": [{
    "event_sources": [{"id": "<pixel_id>", "type": "pixel"}],
    "retention_seconds": <N × 86400>,
    "filter": {"operator": "and", "filters": [
      {"field": "url", "operator": "i_contains", "value": "<domain>"}
    ]}
  }]}
}
```

Pixel ID shorthand: `chotot.com → YOUR_EVENT_SOURCE_ID` · `nhatot.com → YOUR_EVENT_SOURCE_ID` · `vieclamtot.com → YOUR_EVENT_SOURCE_ID`

**LOOKALIKE — based on existing audience**
```python
create_lookalike_audience(
  act_id="YOUR_AD_ACCOUNT_ID",
  name="lal_<source_name>_1pct_VN",
  origin_audience_id="<source_id>",
  country="VN",
  ratio=0.01,          # 1% most similar; dùng 0.02–0.05 cho reach rộng hơn
  lookalike_type="similarity"
)
```

**CUSTOM — CRM upload (email/phone)**
```python
# Bước 1: tạo container
create_custom_audience(act_id, name, subtype="CUSTOM")  # → audience_id

# Bước 2: upload data (LLM tự hash SHA-256 khi is_raw=True)
upload_custom_audience_users(audience_id, emails=[...])
# hoặc
upload_custom_audience_users(audience_id, phones=["+849090909", ...])
```

### Naming convention
```
<type>_<signal>_l<N>d        ví dụ: app_install_l21d, web_nhatot_l30d
lal_<source>_<pct>pct_<geo>  ví dụ: lal_open_app_l30d_1pct_VN
crm_<segment>_<yyyymm>       ví dụ: crm_high_value_202605
```

### Sau khi tạo audience mới
→ Append ID mới vào bảng "Custom Audiences có sẵn" bên trên trong session này.

---

## Creative Source Resolution (LUÔN làm TRƯỚC survey)

> User non-tech sẽ gửi file, link, hay mô tả — không bao giờ biết ID hay hash. LLM phải tự resolve.

### Nguồn video

| User cung cấp | LLM làm gì |
|---|---|
| Local path (`.mp4`, `.mov`) | `upload_ad_video(act_id, path)` → lấy `video_id` |
| Google Drive URL | `upload_ad_video(act_id, gdrive_url)` → tự download rồi upload |
| Facebook reel/post URL `facebook.com/reel/ID` | Extract ID từ URL → dùng `video_id=ID` trong `video_data`. Nếu lỗi 1885183/1487472 → báo user chọn nguồn khác |
| Mô tả ("video Oppo Find N6") | `get_page_posts(page_id, limit=50)` → fuzzy match keyword → lấy `post_id` |
| YouTube URL | ❌ FB không chấp nhận. Yêu cầu user tải về local |

### Nguồn ảnh / thumbnail

| User cung cấp | LLM làm gì |
|---|---|
| Local path (`.jpg`, `.png`) | `upload_ad_image(act_id, path)` → lấy `hash` |
| Google Drive URL | `upload_ad_image(act_id, gdrive_url)` → tự download rồi upload |
| URL ảnh công khai | `upload_ad_image(act_id, url)` → tự download rồi upload |
| Không có ảnh (cần thumbnail cho video) | `GET /{video_id}?fields=thumbnails` → lấy preferred URI → `upload_ad_image(act_id, thumbnail_uri)` → lấy `hash` |

### Nguồn ad copy

| User cung cấp | LLM làm gì |
|---|---|
| Text trực tiếp | Dùng ngay |
| "Dùng nội dung post FB" | `get_page_posts()` → lấy `message` |
| Không cung cấp | LLM gợi ý 1–2 dòng copy dựa trên objective + Chợ Tốt brand |

### Creative error quick-ref

| Code | Nguyên nhân | Fix |
|---|---|---|
| `1885183` | Dark post không public (app dev mode) | App đã live → dùng `object_story_spec`. Nếu vẫn lỗi: post thuộc app cũ, dùng nguồn khác |
| `1487472` | Post không eligible (nhạc bản quyền / policy) | Upload video mới hoặc dùng post khác |
| `1815159` | Post không có link CTA, không match TRAFFIC objective | Dùng `object_story_spec` + `video_data` thay vì `object_story_id` |
| `1885031` | CTA link không khớp `promoted_object` store URL | CTA value phải là app store URL hoặc universal link match app |
| `1443226` | `video_data` thiếu thumbnail | Lấy thumbnail từ `/{video_id}?fields=thumbnails` → upload lấy hash |

---

## Workflow (5 bước)

### 1 — Survey (bỏ qua nếu đã biết)
- Account → default `YOUR_AD_ACCOUNT_ID`
- Campaign name, objective, budget/ngày, duration
- Targeting: geo + interest hoặc custom audience
- Creative source: user gửi gì? → **resolve ngay theo bảng trên**

### 2 — Validate
- [ ] objective × optimization_goal × billing_event × destination_type hợp lệ (xem matrix)
- [ ] attribution_spec đúng per matrix (APP_INSTALLS → 1d ONLY; omit khi engagement/awareness)
- [ ] Campaign có `daily_budget` + `bid_strategy`
- [ ] City key là numeric string (không phải `"VN:..."`)
- [ ] Interest trong `flexible_spec`, không phải root `interests`
- [ ] `APP_INSTALLS` campaign → targeting BẮT BUỘC có `user_os` khớp platform của app:
  - Android app (`YOUR_APP_ID`) → `"user_os": ["Android"]`
  - iOS app → `"user_os": ["iOS"]` (iOS app_id chưa có trong cache — hỏi user)
  - **Retargeting** (`OUTCOME_TRAFFIC` / `OFFSITE_CONVERSIONS` nhắm app users) → **KHÔNG cần** `user_os` vì audience có cả Android lẫn iOS
- [ ] Không retry liên tiếp khi lỗi → trigger block 2859015

### 3 — Tạo Campaign
```json
{"act_id": "...", "name": "...", "objective": "OUTCOME_*",
 "status": "PAUSED", "special_ad_categories": [],
 "daily_budget": 1000, "bid_strategy": "LOWEST_COST_WITHOUT_CAP"}
```

### 4 — Tạo Adset
```json
{
  "act_id": "...", "name": "...", "campaign_id": "...",
  "optimization_goal": "...", "billing_event": "IMPRESSIONS",
  "destination_type": "ON_POST",
  "targeting": {
    "geo_locations": {"countries": ["VN"], "location_types": ["home","recent"]},
    "flexible_spec": [{"interests": [{"id": "6003289911338", "name": "Điện thoại thông minh"}]}]
  },
  "attribution_spec": [{"event_type": "CLICK_THROUGH", "window_days": 1}],
  "status": "PAUSED", "start_time": "2026-05-01T00:00:00+0700"
}
```

**Resolve audience IDs (làm trước khi điền targeting):**
1. Check Known Data Cache bên trên → lấy ID theo tên audience
2. Nếu không có trong cache → `get_audiences(act_id)` → search theo tên → lấy ID
3. Nếu audience chưa tồn tại → tạo mới theo "Audience Creation" section

**Targeting patterns:**
- Retargeting: `"custom_audiences": [{"id": "..."}]` thay `flexible_spec`
- App re-engagement (retargeting existing users, cross-platform): thêm vào `targeting`:
  ```json
  "user_device": ["Android_Smartphone", "Android_Tablet"],
  "app_install_state": "not_installed"
  ```
  ← KHÔNG thêm `user_os` ở đây — audience có cả Android lẫn iOS, giới hạn user_os sẽ cắt bớt reach
- App install mới (Android): thêm `"user_os": ["Android"]` vào targeting (xem Validate rule)
- Exclude active users: `"excluded_custom_audiences": [{"id": "120236296021420099"}, {"id": "120235061993770099"}]`
- Attribution window: xem Compatibility Matrix — điền đúng per objective
  - ⚠️ `APP_INSTALLS` chỉ hỗ trợ **1-day click window** — dùng `7d` sẽ bị lỗi

**promoted_object** (bắt buộc với app/conversion campaigns):
```json
// App re-engagement
{"application_id": "YOUR_APP_ID", "custom_event_type": "CONTENT_VIEW", "object_store_url": "http://play.google.com/store/apps/details?id=com.chotot.vn", "smart_pse_enabled": false}

// App + catalog
{"application_id": "YOUR_APP_ID", "custom_event_type": "ADD_TO_CART", "product_set_id": "PRODUCT_SET_ID", "object_store_url": "http://play.google.com/store/apps/details?id=com.chotot.vn", "smart_pse_enabled": false}

// Web conversion
{"pixel_id": "YOUR_APP_ID", "custom_event_type": "OTHER", "custom_event_str": "VA_click_button"}
```

### 5 — Tạo Creative + Ad
```json
// Creative từ post có sẵn (post boost)
{"act_id": "...", "name": "...", "object_story_id": "300829936671250_POST_ID"}

// Creative single image/video (traffic/app)
{"act_id": "...", "name": "...", "object_story_spec": {
  "page_id": "YOUR_PAGE_ID",
  "link_data": {"link": "https://chotot.com/...", "message": "...", "name": "...", "image_hash": "IMAGE_HASH"}
}}

// Ad (mỗi adset nên có 2 ads: 1 video + 1 image để A/B)
{"act_id": "...", "name": "vid1", "adset_id": "...", "creative_id": "...", "status": "PAUSED",
 "tracking_specs": [
   {"action.type": ["offsite_conversion"], "fb_pixel": ["YOUR_ID"]},
   {"action.type": ["app_custom_event"], "application": ["YOUR_ID"]},
   {"action.type": ["mobile_app_install"], "application": ["YOUR_ID"]}
 ]}
```

**Creative format thực tế 2026:** 34% single video · 34% single image · 28% post boost · 2% carousel · 2% catalog

---

## Production Templates (2026 patterns)

### T1 — App Re-engagement (most common)
```
Campaign: OUTCOME_TRAFFIC | daily 2000–3000 | LOWEST_COST_WITHOUT_CAP
Adset:
  optimization_goal: LINK_CLICKS | billing: IMPRESSIONS
  attribution_spec: CLICK_THROUGH 7d
  targeting:
    countries: VN | age: 18–65
    custom_audiences: [open_app_l30d, visited_web_chotot_l30d]
    excluded_custom_audiences: [abr-active_l30d_not_install_l7d, open_app_30d]
    user_device: ["Android_Smartphone"]  ← optional device hint, KHÔNG cần user_os (audience cross-platform)
  promoted_object: app_id 221564734660253 | custom_event_type: CONTENT_VIEW
Ads: vid1 + image1 (2 ads)
Tracking: offsite_conversion (pixel 673880382740519) + app_custom_event + mobile_app_install
```

### T2 — Post Boost / Engagement
```
Campaign: OUTCOME_ENGAGEMENT | daily 500–1500 | LOWEST_COST_WITHOUT_CAP
Adset:
  optimization_goal: POST_ENGAGEMENT | billing: IMPRESSIONS | destination_type: ON_POST
  attribution_spec: (omit)
  targeting: countries VN + custom_audiences hoặc interests
Ad:
  creative: object_story_id = "300829936671250_POST_ID"   ← lấy qua get_page_posts
  conversion_specs: [{"action.type": ["post_engagement"], "page": ["PAGE_ID"], "post": ["POST_ID"]}]
```

### T3 — Traffic Clicklink / Adview
```
Campaign: OUTCOME_TRAFFIC | daily 2000–3000 | LOWEST_COST_WITHOUT_CAP
Adset:
  optimization_goal: LINK_CLICKS | billing: IMPRESSIONS
  attribution_spec: CLICK_THROUGH 1d
  targeting: countries VN + custom_audiences (retarget) hoặc interests (prospecting)
  destination_type: omit (UNDEFINED)
Ads: vid1 + image1 (2 ads per adset)
```

### T4 — Livestream Boost (job account pattern)
```
Campaign: OUTCOME_ENGAGEMENT | lifetime_budget (tổng ngân sách cả livestream) | AUCTION
  start_time: ngay trước khi live | stop_time: khi livestream kết thúc
Adset:
  optimization_goal: POST_ENGAGEMENT | destination_type: ON_POST
Ad: object_story_id của video đang live
→ Tạo 1 original + 1 copy, chạy song song để đảm bảo delivery
```

---

## Error Handling

| Error | Nguyên nhân | Fix |
|---|---|---|
| `2859015` | Account bị block tạm thời do nhiều failed calls | Đợi 30–60 phút, không retry ngay |
| `2490487` | Adset thiếu budget/bid_strategy | Campaign thiếu CBO params — tạo lại đúng pattern |
| `1487079` | `location_types` ở sai level | Phải nằm trong `geo_locations`, không ở root |
| `2654` | ENGAGEMENT custom audience invalid event | API v25.0 bug — dùng audience có sẵn hoặc tạo thủ công |
| `page_access_token_required` | User token không đủ quyền đọc page posts | Dùng token `ads_mcp`: `GET /me/accounts` → lấy page token |
| `100` geo error | City key dạng string `"VN:..."` | Dùng numeric key, lấy qua `search_geo_locations` |
| `100` interest error | Interest ID không còn valid | Dùng `search_targeting_interests` để lấy ID mới |
| `100` attribution error | `APP_INSTALLS` không hỗ trợ `window_days: 7` | Đổi thành `window_days: 1` hoặc bỏ `attribution_spec` hoàn toàn |

---

## Tool Quick Reference

| Task | Tool |
|---|---|
| List ad accounts | `list_ad_accounts` |
| List audiences | `get_audiences(act_id)` |
| Tạo APP/WEBSITE audience | `create_custom_audience(act_id, name, subtype, rule, retention_days)` — xem Rule templates |
| Tạo CUSTOM audience (CRM) | `create_custom_audience` → `upload_custom_audience_users` |
| Tạo lookalike | `create_lookalike_audience(act_id, name, origin_audience_id, country, ratio)` |
| Tìm interest ID | `search_targeting_interests(query)` |
| Tìm city key | `search_geo_locations(query, ["city"])` |
| Lấy posts của page | `get_page_posts(page_id, page_access_token=...)` |
| Tạo campaign | `create_campaign` |
| Tạo adset | `create_adset` |
| Update adset | `update_adset(adset_id, targeting=...)` |
| Tạo creative | `create_ad_creative(act_id, name, object_story_id=...)` |
| Tạo ad | `create_ad` |
| Copy adset | `copy_adset(adset_id, campaign_id)` |
| Insights | `get_campaign_insights`, `get_adset_insights`, `get_ad_insights` |
| A/B test | `create_split_test`, `get_split_test` |
| Budget schedule | `create_budget_schedule(campaign_id, ...)` |
