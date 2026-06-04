# Software Requirements Specification (SRS)
## VinBot Travel — AI Gợi Ý Lịch Trình Du Lịch Vinpearl

| | |
|---|---|
| **Tên hệ thống** | VinBot Travel — Vinpearl AI Planner |
| **Phiên bản tài liệu** | 1.0 |
| **Phiên bản phần mềm** | 2.0.0 |
| **Ngày** | 2026-06-04 |
| **Nhóm** | Batch02 — Day05/06 AI Product Lab |
| **Trạng thái** | Draft (Prototype) |
| **Tài liệu liên quan** | [evidence_pack.md](evidence_pack.md), [tai-lieu-du-an.md](tai-lieu-du-an.md), [HUONG-DAN-CHAY.md](../HUONG-DAN-CHAY.md) |

---

## Mục lục

1. [Giới thiệu](#1-giới-thiệu)
2. [Mô tả tổng quan](#2-mô-tả-tổng-quan)
3. [Yêu cầu giao diện ngoài](#3-yêu-cầu-giao-diện-ngoài)
4. [Yêu cầu chức năng](#4-yêu-cầu-chức-năng)
5. [Yêu cầu phi chức năng](#5-yêu-cầu-phi-chức-năng)
6. [Mô hình dữ liệu](#6-mô-hình-dữ-liệu)
7. [Use cases](#7-use-cases)
8. [Ma trận truy vết yêu cầu](#8-ma-trận-truy-vết-yêu-cầu)
9. [Phụ lục](#9-phụ-lục)

---

## 1. Giới thiệu

### 1.1 Mục đích (Purpose)

Tài liệu này đặc tả yêu cầu phần mềm cho **VinBot Travel** — một trợ lý hội thoại (chatbot) dùng AI giúp khách du lịch lần đầu **lập lịch trình, tra phòng và xem ưu đãi** tại các điểm đến Vinpearl. Tài liệu hướng tới: nhóm phát triển (build/test), người chấm demo, và làm cơ sở mở rộng sau Day 06.

### 1.2 Phạm vi (Scope)

VinBot Travel **cung cấp**:

- Gợi ý **lịch trình du lịch** 2N1Đ tại một điểm đến Vinpearl cụ thể, theo phong cách người dùng.
- Tra **thông tin phòng** Vinpearl theo khu vực, kèm trạng thái còn/hết phòng và điều hướng khi hết.
- Tra **ưu đãi** đang còn hiệu lực, kiểm tra theo ngày.

VinBot Travel **không** làm:

- Không đặt phòng/thanh toán thực (chỉ dẫn link đặt).
- Không tư vấn ngoài hệ sinh thái Vinpearl (điều hướng sang cơ sở gần nhất nếu có).
- Không cung cấp giá realtime (giá/ưu đãi là dữ liệu mẫu cố định, kèm nguồn).

### 1.3 Định nghĩa, từ viết tắt (Definitions)

| Thuật ngữ | Ý nghĩa |
|---|---|
| **LLM** | Large Language Model (mô hình ngôn ngữ lớn sinh nội dung) |
| **Grounding** | Neo câu trả lời AI vào dữ liệu thật để chống "bịa" |
| **Intent** | Ý định người dùng: lịch trình / phòng / ưu đãi / đặt phòng |
| **Destination (loc)** | Điểm đến Vinpearl (phu-quoc, nha-trang, …) |
| **Style** | Phong cách chuyến đi: nghỉ dưỡng / vui chơi / văn hoá |
| **Augmentation** | AI hỗ trợ/gợi ý, con người quyết định cuối |
| **Source of truth** | Database SQLite (các bảng `vp_*`), seed từ file `.sql` |

### 1.4 Tài liệu tham chiếu (References)

- Evidence pack 7 artifact — [evidence_pack.md](evidence_pack.md)
- Mã nguồn lõi — [backend/services/chatbot.py](../backend/services/chatbot.py), [backend/database.py](../backend/database.py)
- Lược đồ dữ liệu — [backend/vinpearl_itinerary.sql](../backend/vinpearl_itinerary.sql)
- Chuẩn tham chiếu cấu trúc: IEEE Std 830-1998 (SRS).

### 1.5 Tổng quan tài liệu (Overview)

Phần 2 mô tả bối cảnh & ràng buộc; phần 3 đặc tả giao diện; phần 4–5 là yêu cầu chức năng và phi chức năng có mã định danh; phần 6–8 mô tả dữ liệu, use case và truy vết.

---

## 2. Mô tả tổng quan

### 2.1 Bối cảnh sản phẩm (Product Perspective)

VinBot Travel là hệ thống độc lập gồm **frontend chat (React)** ↔ **backend API (FastAPI)** ↔ **lớp dữ liệu (SQLite)** + **LLM provider** (tuỳ chọn, đa nhà cung cấp). Log hội thoại cũng lưu vào **SQLite**.

```text
┌──────────────┐   POST /api/chat/    ┌────────────────────────────────────────┐
│  Frontend    │ ───────────────────► │  Backend (FastAPI)                       │
│  React+Vite  │ ◄─────────────────── │   routers/chat.py                        │
└──────────────┘   reply + meta       │     │                                    │
                                      │     ▼  services/chatbot.py               │
                                      │   ┌──────────────────────────────────┐   │
                                      │   │ Lớp 1: _rule_based_reply()       │   │
                                      │   │   → database.py (get_vp_rooms,   │   │
                                      │   │     get_vp_promotions, …)        │──┼──► SQLite
                                      │   │   → LLM provider (sinh timeline) │──┼──► LLM (tuỳ chọn)
                                      │   ├──────────────────────────────────┤   │   (vp_destination, vp_resort,
                                      │   │ Lớp 2: AI provider (fallback)    │   │    vp_room, vp_promotion,
                                      │   └──────────────────────────────────┘   │    bookings, chat_logs)
                                      │   database.py → SQLite (logs hội thoại)  │
                                      └────────────────────────────────────────┘
```

> **Nguồn dữ liệu thật (source of truth) là database SQLite** (các bảng `vp_destination`, `vp_resort`, `vp_room`, `vp_promotion`), được seed lúc khởi động từ `seed_vinpearl_data()`. Lược đồ thiết kế đầy đủ nằm trong [backend/vinpearl_itinerary.sql](../backend/vinpearl_itinerary.sql). (Phiên bản cũ dựa trên file `vinpearl.json` đã được loại bỏ.)

### 2.2 Chức năng chính (Product Functions)

- F1: Gợi ý lịch trình theo địa điểm + phong cách.
- F2: Tra phòng theo khu vực + điều hướng khi hết phòng.
- F3: Tra ưu đãi còn hiệu lực theo ngày.
- F4: Định tuyến hội thoại (chào hỏi, hỏi lại, ngoài phạm vi, ngoài Vinpearl).
- F5: Ghi log & thống kê token/chi phí.

### 2.3 Đặc điểm người dùng (User Characteristics)

| Nhóm | Đặc điểm | Nhu cầu chính |
|---|---|---|
| Khách du lịch lần đầu | Ít kinh nghiệm, dễ rối khi tự ghép lịch | Một lịch trình sắp sẵn, đáng tin |
| Khách đã biết điểm đến | Cần tra nhanh phòng/ưu đãi | Thông tin chính xác, có nguồn |
| Người chấm/demo | Đánh giá 4 paths | Hệ thống chạy ổn định, có fallback |

### 2.4 Ràng buộc (Constraints)

- **C1:** Phòng và ưu đãi **không được sinh bởi LLM** — chỉ truy vấn từ **database** (`vp_room`, `vp_promotion`); LLM chỉ dùng để sinh phần *timeline* lịch trình.
- **C2:** Mọi phòng/ưu đãi đều có cột `source_url` trong DB; câu trả lời phải kèm liên kết **"Xem nguồn"**.
- **C3:** VinWonders + Vinpearl Safari **không** xếp chung một ngày (ràng buộc giờ mở cửa).
- **C4:** Trả lời bằng **tiếng Việt**.
- **C5:** Ưu đãi chỉ hợp lệ khi `is_active = 1`, `is_verified = 1` và ngày hiện tại nằm trong `[valid_from, valid_to]` (lọc trực tiếp ở câu SQL trong `get_vp_promotions`).

### 2.5 Giả định & phụ thuộc (Assumptions & Dependencies)

- **A1:** Có thể không có API key LLM → hệ thống vẫn chạy bằng **lớp rule-based** (truy vấn DB) làm phản hồi chính.
- **A2:** Dữ liệu phòng/ưu đãi trong DB là **mẫu (seed) cố định** cho prototype, không phải realtime; mỗi bản ghi có `source_url`.
- **A3:** Lớp lưu trữ hỗ trợ **SQLite** (mặc định) hoặc **PostgreSQL** (`_USE_PG`).
- **A4:** Phụ thuộc tuỳ chọn vào LLM provider: OpenAI / Gemini / Claude / OpenRouter / Ollama (auto-detect).

### 2.6 Quyết định Auto/Augmentation

Hệ thống là **Augmentation**: AI gợi ý lịch trình + phòng + ưu đãi, **người dùng quyết định cuối** (decider). Lý do: liên quan tiền và sở thích cá nhân; rủi ro AI bịa giá/ưu đãi cao.

---

## 3. Yêu cầu giao diện ngoài

### 3.1 Giao diện người dùng (UI)

- Cửa sổ chat web (React + Tailwind): khung tin nhắn, ô nhập, sidebar, chỉ báo "đang gõ".
- Câu trả lời render **Markdown** (đậm, danh sách, liên kết bấm được).

### 3.2 Giao diện phần mềm — API (`backend/routers/chat.py`)

| Method | Endpoint | Request | Response |
|---|---|---|---|
| `POST` | `/api/chat/` | `{messages:[{role,content}], session_id?}` | `{reply, meta}` |
| `GET` | `/api/chat/logs` | `limit`, `session_id` | `{total, logs}` |
| `GET` | `/api/chat/logs/stats` | — | thống kê token/cost theo provider/model |
| `GET` | `/health` | — | `{status, ai_provider, model}` |

### 3.3 Giao diện truyền thông

- HTTP/JSON; CORS cấu hình qua `CORS_ORIGINS`.

### 3.4 Giao diện phần cứng

- Không yêu cầu phần cứng đặc biệt; chạy được trên máy cá nhân / Docker.

---

## 4. Yêu cầu chức năng

> Quy ước mức ưu tiên: **M** = Must, **S** = Should, **C** = Could.

### 4.1 FR-1 — Gợi ý lịch trình (F1)

| ID | Yêu cầu | Ưu tiên |
|---|---|---|
| **FR-1.1** | Hệ thống PHẢI nhận diện địa điểm Vinpearl từ tin nhắn hoặc lịch sử hội thoại, đối chiếu với bảng `vp_destination`. | M |
| **FR-1.2** | Hệ thống PHẢI thu thập 3 thông tin: **đi với ai** (`who`), **ngân sách** (`budget`), **phong cách/sở thích** (`style`). | M |
| **FR-1.3** | Khi thông tin còn thiếu/mơ hồ, hệ thống PHẢI **hỏi lại** thay vì đoán (low-confidence). | M |
| **FR-1.4** | Khi đã đủ thông tin, hệ thống PHẢI sinh timeline theo từng ngày, chia **Sáng/Chiều/Tối**, mỗi hoạt động kèm **một dòng lý do**. | M |
| **FR-1.5** | Timeline CHỈ được xếp từ **điểm tham quan có thật** (bảng `vp_attraction` / dữ liệu seed); cấm thêm địa điểm ngoài dữ liệu và cấm tự bịa giá/ưu đãi. | M |
| **FR-1.6** | Khi không có LLM hoặc lỗi, hệ thống PHẢI dùng **bộ dựng lịch trình rule-based** (`_build_itinerary` / các hàm `_vp_*` trong `chatbot.py`) làm fallback. | M |
| **FR-1.7** | Hệ thống PHẢI tự gắn thêm **1 khu phòng gợi ý** (`get_vp_rooms`) và **tối đa 1 ưu đãi còn hạn** (`get_vp_promotions`) kèm lý do. | M |
| **FR-1.8** | Hệ thống PHẢI tuân ràng buộc **không** xếp VinWonders + Safari chung một ngày. | M |

### 4.2 FR-2 — Tra phòng theo khu vực (F2)

| ID | Yêu cầu | Ưu tiên |
|---|---|---|
| **FR-2.1** | Hệ thống PHẢI truy vấn phòng theo địa điểm + nhu cầu người dùng (`get_vp_rooms`: lọc theo `destination_id`, `suitable_for`, `style`). | M |
| **FR-2.2** | Hệ thống PHẢI hiển thị loại phòng phù hợp với **giá/đêm**, sức chứa, view, kèm lý do gợi ý. | M |
| **FR-2.3** | Phòng PHẢI được **chấm điểm và sắp xếp theo độ khớp** (`_vp_room_match_score`); ưu tiên phòng trong **đúng bậc ngân sách** (`_room_in_budget_tier`). | M |
| **FR-2.4** | Khi **không có phòng khớp đúng bậc ngân sách**, hệ thống PHẢI **gợi hướng khác** (nới điều kiện / phòng rẻ hơn) thay vì trả về rỗng. | M |
| **FR-2.5** | Mỗi phòng PHẢI kèm liên kết **"Xem nguồn"** lấy từ cột `source_url`. | M |

### 4.3 FR-3 — Tra ưu đãi (F3)

| ID | Yêu cầu | Ưu tiên |
|---|---|---|
| **FR-3.1** | Hệ thống PHẢI chỉ hiển thị ưu đãi **còn hiệu lực**: `is_active=1`, `is_verified=1`, và `today BETWEEN valid_from AND valid_to` (lọc tại SQL trong `get_vp_promotions`). | M |
| **FR-3.2** | Mỗi ưu đãi PHẢI nêu: tên, mức/loại giảm, phạm vi áp dụng (resort/destination), điều kiện, thời hạn, **nguồn** (`source_url`). | M |
| **FR-3.3** | Khi không có ưu đãi hợp lệ, hệ thống PHẢI nói rõ *"chưa có ưu đãi phù hợp"* và gợi link theo dõi — **không được bịa**. | M |

### 4.4 FR-4 — Định tuyến hội thoại (F4)

| ID | Yêu cầu | Ưu tiên |
|---|---|---|
| **FR-4.1** | Lời chào đơn thuần (không địa điểm/intent) PHẢI trả về thông điệp chào + giới thiệu 3 chức năng. | M |
| **FR-4.2** | Khi người dùng nhắc địa điểm **không có Vinpearl**, hệ thống PHẢI xin lỗi và (nếu có) gợi **cơ sở Vinpearl gần nhất**. | S |
| **FR-4.3** | Tin nhắn **ngoài phạm vi** (không intent, không địa điểm, không từ khoá du lịch) PHẢI trả về thông điệp out-of-scope. | M |
| **FR-4.4** | Trong phạm vi nhưng chưa rõ địa điểm → hệ thống PHẢI hỏi địa điểm. | M |
| **FR-4.5** | Hệ thống PHẢI phân loại intent (deal / room / booking / itinerary) và định tuyến đúng hàm xử lý. | M |
| **FR-4.6** | Hệ thống PHẢI hỗ trợ **correction**: khi người dùng đổi phong cách giữa hội thoại, lịch trình/phòng cập nhật theo lựa chọn mới nhất. | M |

### 4.5 FR-5 — Logging & thống kê (F5)

| ID | Yêu cầu | Ưu tiên |
|---|---|---|
| **FR-5.1** | Hệ thống NÊN ghi log hội thoại (kèm `session_id`) vào SQLite. | S |
| **FR-5.2** | Hệ thống NÊN cung cấp endpoint thống kê token/chi phí theo provider/model. | C |

---

## 5. Yêu cầu phi chức năng

| ID | Loại | Yêu cầu |
|---|---|---|
| **NFR-1** | **Độ tin cậy / An toàn dữ liệu** | Phòng & ưu đãi không bao giờ do LLM sinh; chỉ truy vấn từ database (`vp_room`, `vp_promotion`). Không khớp → "chưa có", không bịa. (↔ C1, FR-2/3) |
| **NFR-2** | **Khả năng truy nguồn** | Mọi phòng/ưu đãi đều có `source_url` trong DB → câu trả lời kèm link "Xem nguồn". (↔ C2) |
| **NFR-3** | **Tính sẵn sàng** | Chạy được khi không có API key LLM (lớp rule-based truy vấn DB). (↔ A1, FR-1.6) |
| **NFR-4** | **Tính kiểm chứng ưu đãi** | Ưu đãi có cờ `is_verified` + `last_verified_at`; chỉ ưu đãi đã kiểm chứng & còn hạn mới hiển thị. (↔ C5, FR-3.1) |
| **NFR-5** | **Khả năng cấu hình** | Dữ liệu nghiệp vụ nằm trong DB (seed từ file `.sql`), sửa dữ liệu không cần đổi code. |
| **NFR-6** | **Khả chuyển / Triển khai** | Đóng gói Docker Compose + Nginx; chạy local hoặc container. |
| **NFR-7** | **Khả mở rộng provider** | Hỗ trợ ≥5 LLM provider với auto-detection. |
| **NFR-8** | **Bản địa hoá** | Toàn bộ phản hồi tiếng Việt. (↔ C4) |
| **NFR-9** | **Khả dụng (Usability)** | Phản hồi render Markdown, liên kết bấm được, giọng văn thân thiện, luôn có lý do cho mỗi lựa chọn. |
| **NFR-10** | **Hiệu năng** | Phản hồi không-LLM (phòng/ưu đãi) trả về tức thì (tra cứu dữ liệu cục bộ). |

---

## 6. Mô hình dữ liệu

**Source of truth: database** (SQLite mặc định, hoặc PostgreSQL). Bảng runtime (`vp_*`) được seed lúc khởi động bởi `seed_vinpearl_data()`; lược đồ thiết kế đầy đủ (chuẩn quan hệ, có khoá ngoại) nằm trong [backend/vinpearl_itinerary.sql](../backend/vinpearl_itinerary.sql).

### 6.1 Các bảng cốt lõi (phục vụ 3 tính năng)

| Bảng | Vai trò | Trường chính |
|---|---|---|
| `Destination` | Điểm đến Vinpearl | `destination_name`, `province`, `region`, `best_months`, `avg_trip_days` |
| `Resort` | Cơ sở lưu trú theo điểm đến | `resort_name`, `resort_type`, `distance_to_center_km`, `source_url` |
| `Room_Type` | Loại phòng + giá | `type_name`, `capacity_adults/children`, `view_type`, `budget_level`, `price_per_night`, `breakfast_included`, `source_url` |
| `Promotion` | Ưu đãi | `discount_type`, `discount_value`, `valid_from/to`, `min_nights`, `conditions`, **`is_verified`**, **`last_verified_at`**, `source_url` |
| `Attraction` | Điểm tham quan | `category`, `open_time/close_time`, `open_days`, `duration_hours`, `entry_fee_*`, `source_url` |
| `Travel_Matrix` | Thời gian/khoảng cách di chuyển | `from_location`, `to_location`, `duration_minutes`, `distance_km` |

### 6.2 Các bảng phiên & output AI

| Bảng | Vai trò |
|---|---|
| `User_Session`, `User_Input` | Lưu phiên + 3 câu trả lời (group/budget/preference) + cờ `is_clarified` (low-confidence) |
| `Itinerary`, `Itinerary_Timeline` | Lịch trình AI sinh + từng slot (day/time_slot/attraction/`ai_reason`) |
| `User_Correction` | Lưu thay đổi của người dùng (đổi preference/budget/…) → path **Correction** |
| `User_Feedback` | Đánh giá lịch trình (rating, `promotion_accurate`) |
| `AI_Decision_Log` | Audit từng quyết định AI; có cờ **`is_hallucination`** và `data_source_ids` để truy nguồn |

### 6.3 Cơ chế chống "AI bịa" trong lược đồ

- `Promotion.is_verified` + `last_verified_at`: chỉ ưu đãi đã kiểm chứng & còn hạn mới được chọn (↔ FR-3.1, NFR-4).
- `*.source_url` ở mọi bảng dữ liệu → bảo đảm "Xem nguồn" (↔ NFR-2).
- `AI_Decision_Log.is_hallucination` + `data_source_ids`: ghi lại mọi quyết định để kiểm tra hậu kỳ (↔ NFR-1).

---

## 7. Use cases

### UC-01: Lập lịch trình (Happy path)

- **Actor:** Khách du lịch
- **Tiền điều kiện:** Người dùng cung cấp địa điểm + phong cách.
- **Luồng chính:**
  1. Người dùng: *"lịch trình Phú Quốc 2N1Đ thích vui chơi"*.
  2. Hệ thống nhận diện loc=phu-quoc, style=vui chơi.
  3. Hệ thống sinh timeline 2N1Đ (Sáng/Chiều/Tối + lý do).
  4. Hệ thống gắn 1 khu phòng + 1 ưu đãi còn hạn.
- **Hậu điều kiện:** Người dùng nhận lịch trình đầy đủ kèm nguồn.
- **Truy vết:** FR-1.1→1.8.

### UC-02: Làm rõ khi mơ hồ (Low-confidence)

- Người dùng: *"lịch trình Nha Trang"* (thiếu phong cách).
- Hệ thống **hỏi lại** phong cách/số ngày thay vì đoán. → FR-1.3.

### UC-03: Tra phòng theo nhu cầu & ngân sách

- Người dùng: *"phòng Phú Quốc cho gia đình, ngân sách trung"*.
- `get_vp_rooms` lọc + chấm điểm; nếu không có phòng đúng bậc ngân sách → gợi nới điều kiện / phòng rẻ hơn. → FR-2.1, FR-2.3, FR-2.4.

### UC-04: Tra ưu đãi không có (Failure)

- Người dùng: *"ưu đãi Hạ Long"*.
- Không có ưu đãi hợp lệ → *"chưa có ưu đãi phù hợp"* + link theo dõi. → FR-3.3.

### UC-05: Sửa lựa chọn (Correction)

- Người dùng đổi *"thích biển"* → *"thích vui chơi"*.
- Hệ thống đọc lựa chọn mới nhất từ lịch sử và cập nhật lịch trình/phòng. → FR-4.6.

### UC-06: Hỏi địa điểm ngoài Vinpearl

- Người dùng: *"ưu đãi ở Đà Lạt"*.
- Hệ thống xin lỗi + gợi cơ sở gần nhất (Nha Trang). → FR-4.2.

---

## 8. Ma trận truy vết yêu cầu

| Pain / Evidence | Yêu cầu đáp ứng | Code / Bảng |
|---|---|---|
| Mở nhiều tab, mất thời gian tổng hợp | FR-1.4, FR-1.7 | `_rule_based_reply`, `_build_itinerary`, `get_vp_rooms`, `get_vp_promotions` |
| Sợ sắp sai giờ / điểm đóng cửa | FR-1.5, FR-1.8, C3 | bảng `Attraction` (`open_time/close_time`), `Travel_Matrix` |
| Banner ưu đãi không rõ áp cho ngày nào | FR-3.1, FR-3.2 | `get_vp_promotions` (lọc theo ngày) |
| Rủi ro AI bịa phòng/ưu đãi | NFR-1, NFR-2, FR-3.3 | `get_vp_*` (truy vấn DB), `Promotion.is_verified`, `AI_Decision_Log.is_hallucination` |
| Mơ hồ nhu cầu → đoán bừa | FR-1.3 | `User_Input.is_clarified`, nhánh hỏi lại trong `_rule_based_reply` |
| Four paths (Happy/Low/Failure/Correction) | UC-01..06 | `get_travel_response_with_meta`, `User_Correction` |

---

## 9. Phụ lục

### 9.1 Stack công nghệ

Backend: Python + FastAPI · LLM: OpenAI/Gemini/Claude/OpenRouter/Ollama (auto-detect) · Lưu trữ & dữ liệu nghiệp vụ: **SQLite** (mặc định) / PostgreSQL, seed từ file `.sql` · Frontend: React + TypeScript + Vite + Tailwind · Triển khai: Docker Compose + Nginx.

### 9.2 Cách chạy (tóm tắt)

```bash
# Backend
cd backend && pip install -r requirements.txt && uvicorn main:app --reload   # :8000
# Frontend
cd frontend && npm install && npm run dev                                     # :3000
# Docker
docker compose up --build
```

Chi tiết: [HUONG-DAN-CHAY.md](../HUONG-DAN-CHAY.md).

### 9.3 Owner plan

| Vai trò | Thành viên |
|---|---|
| Research / evidence | Phạm Thị Tuyết Nga + Nguyễn Thái Hoàng |
| SPEC | Phạm Thị Tuyết Nga |
| Prototype | Nguyễn Đức Toàn + Nguyễn Thái Hoàng + Phạm Thị Tuyết Nga + Nguyễn Ngô Huy Tùng Anh |
| Test / failure path | Nguyễn Đức Toàn + Nguyễn Thái Hoàng + Nguyễn Ngô Huy Tùng Anh |
| Demo / repo | Phạm Thị Tuyết Nga |

### 9.4 Vấn đề còn mở (Open issues)

- Chỉ hỗ trợ độ dài cố định **2N1Đ** ở nhánh dữ liệu (build slice); mở rộng đa độ dài sau.
- Giá/ưu đãi là dữ liệu mẫu, chưa nối nguồn realtime.
- Chưa có xác thực người dùng / đặt phòng thực.
