# VinBot — AI Gợi Ý Lịch Trình Du Lịch Vinpearl Phú Quốc

> **Nhóm HYAX · Lớp C401 · Batch 02 — Day 06 AI Product Hackathon**
> SPEC → Prototype → Demo. Một chatbot AI hỏi 3 câu rồi trả về **một lịch trình đã-sắp-sẵn-và-đáng-tin** cho khách lần đầu đi Phú Quốc.

---

## 👥 Thành viên nhóm

| Họ và tên | Mã học viên | Vai trò chính |
|-----------|-------------|----------------|
| Nguyễn Đức Toàn | 2A202600733 | Prototype · Test / failure path |
| Nguyễn Thái Hoàng | 2A202600573 | Research / evidence · Prototype · Test |
| Phạm Thị Tuyết Nga | 2A202600877 | SPEC · Research · Prototype · Demo / repo |
| Nguyễn Ngô Huy Tùng Anh | 2A202600613 | Prototype · Test / failure path |

> Phân công chi tiết: xem [Owner plan trong SPEC](spec/02-group-spec/evidence_pack.md#7-owner-plan).

---

## 🎯 Vấn đề & sản phẩm

**Người dùng:** khách lần đầu đi Phú Quốc 2N1Đ, đang tự ghép lịch trình.

**Nỗi đau (có bằng chứng — xem [evidence pack](spec/02-group-spec/evidence_pack.md)):** họ không thiếu thông tin, họ **chết ở khâu TỔNG HỢP và SẮP GIỜ** — phải mở ~6 tab (vé VinWonders, Safari, bản đồ, giá phòng, blog), tự đoán giờ di chuyển, không chắc ưu đãi/phòng nào áp được cho ngày mình đi.

**Giải pháp (build slice):**

```
Cho khách lần đầu đi Phú Quốc đang tự ghép lịch trình,
VinBot hỏi 3 câu (đi với ai / ngân sách / thích biển hay vui chơi)
   rồi đề xuất MỘT lịch trình timeline theo sáng/chiều/tối,
   gắn 1 khu phòng Vinpearl phù hợp và tối đa 1 ưu đãi đang áp dụng cho ngày đó,
kèm lý do từng lựa chọn,
và xử lý "AI bịa ưu đãi/phòng" bằng cách CHỈ chọn từ dữ liệu có thật + nút "xem nguồn".
```

**Quyết định Auto/Aug:** **Augmentation** — AI gợi ý, **người dùng quyết cuối** (đổi giờ, đổi phòng, bỏ ưu đãi). Vì liên quan tiền (phòng) và sở thích cá nhân nên không để AI tự hành động.

### 4 luồng (paths) prototype thể hiện

| Path | VinBot xử lý |
|------|--------------|
| **Happy** | Trả lời đủ 3 câu → ra timeline + 1 khu phòng + 1 ưu đãi khớp ngày, kèm lý do |
| **Low-confidence** | Ngân sách "tùy" / mơ hồ → AI hỏi lại 1 câu làm rõ thay vì đoán bừa |
| **Failure** | Không có ưu đãi cho ngày đó → nói thẳng *"chưa có ưu đãi phù hợp"*, **không bịa** |
| **Correction** | User đổi "thích biển" → "thích vui chơi" → lịch trình + phòng cập nhật lại |

### Failure mode nguy hiểm nhất & cách chặn

AI có thể **bịa một ưu đãi / hạng phòng không tồn tại hoặc đã hết hạn** → user đặt theo rồi không áp được → mất tiền, mất niềm tin.
**Cách chặn:** phòng & ưu đãi **chỉ lấy từ dữ liệu cứng** ([`backend/data/vinpearl.json`](codebase/backend/data/vinpearl.json)) + kiểm tra hạn theo ngày; khi không khớp thì show *"chưa có"*. LLM chỉ được dùng để sinh phần văn bản lịch trình, **không được sinh giá / ưu đãi mới**.

---

## 🏗️ Kiến trúc

```
┌─────────────────┐      POST /api/chat       ┌──────────────────────────┐
│  Frontend (SPA) │ ───────────────────────▶ │  Backend (FastAPI)        │
│  React + Vite   │                           │                           │
│  TailwindCSS    │ ◀─────────────────────── │  • Multi-provider AI      │
└─────────────────┘   reply + meta (nguồn)    │  • Grounding vinpearl.json│
                                              │  • Booking flow → SQLite  │
                                              │  • Telegram notify CSKH   │
                                              └──────────────────────────┘
```

**Grounding lai (hybrid):**
- **Lịch trình** → LLM sinh, neo vào dữ liệu điểm tham quan thật; fallback template khi không có LLM.
- **Phòng / giá / ưu đãi** → lấy 100% từ `vinpearl.json`, AI không được bịa.
- Quy tắc cứng được nhúng trong system prompt, ví dụ *"VinWonders + Safari KHÔNG đi cùng 1 ngày (Safari đóng 16:30)"*.

---

## 🛠️ Công cụ, framework & API đã dùng

| Lớp | Công nghệ |
|-----|-----------|
| **Backend** | Python 3.11+ · FastAPI · Uvicorn · Pydantic · httpx |
| **AI providers** | OpenAI (GPT) · Google Gemini · Anthropic Claude · OpenRouter · **Ollama** (local, không cần key) — tự auto-detect theo key có sẵn, fallback rule-based khi mất mạng |
| **Frontend** | React 18 · TypeScript · Vite · TailwindCSS · axios · react-markdown + remark-gfm |
| **Lưu trữ** | SQLite (`bookings.db`) — lưu booking & chat log/token-cost |
| **Tích hợp** | Telegram Bot API — gửi thông báo yêu cầu đặt phòng cho CSKH |
| **Đóng gói** | Docker + docker-compose |

---

## 🚀 Cách chạy prototype

> Yêu cầu: **Python 3.11+** & **Node.js 18+** *(hoặc Docker Desktop)*. Tất cả lệnh chạy trong thư mục [`codebase/`](codebase/).

### Cách 1 — Script 1 lệnh (Windows / PowerShell)

```powershell
cd codebase
.\start.ps1
```

Script tự tạo `.env`, dựng virtualenv + cài deps, `npm install`, rồi mở backend & frontend song song.
**Lần đầu:** mở `.env`, điền API key (chỉ cần 1 provider), chạy lại `.\start.ps1`.

### Cách 2 — Docker (khuyến nghị)

```powershell
cd codebase
Copy-Item .env.example .env   # rồi mở .env điền 1 API key
docker-compose up --build
```

### Cách 3 — Thủ công

```powershell
# Backend
cd codebase/backend
python -m venv venv; .\venv\Scripts\activate
pip install -r requirements.txt
Copy-Item ..\.env.example .env   # điền API key
uvicorn main:app --reload --port 8000

# Frontend (terminal mới)
cd codebase/frontend
npm install
npm run dev
```

### Truy cập

| URL | Mô tả |
|-----|-------|
| http://localhost:3000 | Frontend — giao diện chat |
| http://localhost:8000/docs | API Docs (Swagger) |
| http://localhost:8000/health | Kiểm tra provider AI đang dùng |

📄 Hướng dẫn đầy đủ (Ollama, đổi model, lấy key miễn phí…): [`codebase/HUONG-DAN-CHAY.md`](codebase/HUONG-DAN-CHAY.md)

### Biến môi trường (`.env`)

Chỉ cần **một** trong các key sau (auto-detect theo thứ tự `OPENAI → GEMINI → CLAUDE → OPENROUTER → Ollama`):

```env
AI_PROVIDER=            # để trống = auto-detect
OPENAI_API_KEY=
GEMINI_API_KEY=         # free tier rộng nhất
CLAUDE_API_KEY=
OPENROUTER_API_KEY=
# Không điền key nào → tự fallback Ollama local
TELEGRAM_BOT_TOKEN=     # tùy chọn — thông báo booking cho CSKH
TELEGRAM_CHAT_ID=
```

> ⚠️ **Không commit `.env` hay API key thật.** Dùng `.env.example` làm mẫu.

---

## 📂 Cấu trúc repo

```
Day06-Lop-C401-Nhom-B1-2/
├── README.md                  ← bạn đang đọc
├── spec/                      ← SPEC sản phẩm
│   ├── 01-invidual-workshop/  ← reflection cá nhân từng thành viên
│   └── 02-group-spec/         ← 7 artifact: evidence, opportunity, build slice…
└── codebase/                  ← prototype
    ├── backend/   (FastAPI · services/ · routers/ · data/vinpearl.json)
    ├── frontend/  (React + Vite + Tailwind)
    └── HUONG-DAN-CHAY.md
```

---

## 🎬 Demo

Kịch bản 3–5 phút chạy đủ 4 paths: hỏi 3 câu → timeline 2N1Đ + khu phòng + ưu đãi khớp ngày → thử ngày không có ưu đãi (AI nói *"chưa có"*) → đổi sở thích để lịch cập nhật lại.

---

*Batch 02 · Day 06 — VinUni A20 · AI Thực Chiến · 2026*
