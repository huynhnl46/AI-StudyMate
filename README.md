# AI StudyMate

> Trợ lý học tập thông minh dành cho sinh viên: hỏi đáp, tóm tắt, tạo câu hỏi trắc nghiệm và thẻ ghi nhớ từ chính tài liệu PDF của bạn.

## 1. Giới thiệu

AI StudyMate là ứng dụng Android giúp sinh viên học từ tài liệu của mình: tải lên PDF, hỏi đáp về nội dung, tóm tắt, tạo quiz, tạo flashcard và theo dõi tiến độ.

Lõi kỹ thuật là **RAG** (Retrieval-Augmented Generation, sinh câu trả lời có bổ sung bước truy xuất): hệ thống tìm các đoạn liên quan trong tài liệu, đưa cho mô hình ngôn ngữ lớn (LLM) để viết câu trả lời, và ghi kèm số trang nguồn. Dự án không tự huấn luyện mô hình mới: embedding dùng mô hình có sẵn, câu trả lời do LLM qua API sinh ra.

Dự án thực hiện trong 5 tháng, tác giả là một sinh viên làm một mình.

## 2. Tính năng

| Tính năng | Mô tả | Vai trò |
|---|---|---|
| PDF Assistant | Tải PDF, hỏi đáp, có trích dẫn trang | Lõi |
| AI Summary | Tóm tắt tài liệu | Dựa trên lõi |
| AI Quiz | Sinh câu hỏi trắc nghiệm | Dựa trên lõi |
| Flashcards | Sinh thẻ ghi nhớ | Dựa trên lõi |
| AI Chat | Hỏi đáp kiến thức chung | Mở rộng |
| Study Planner | Lập kế hoạch học tập | Mở rộng |
| Progress | Tiến độ tính từ điểm quiz, thẻ đã ôn, việc đã xong | Mở rộng |

## 3. Công nghệ sử dụng

| Thành phần | Công nghệ |
|---|---|
| Ứng dụng di động | Flutter (Android) |
| Backend | Python, FastAPI |
| Cơ sở dữ liệu | PostgreSQL |
| Cơ sở dữ liệu vector | ChromaDB |
| Embedding | Sentence Transformers, model `intfloat/multilingual-e5-small` (chạy trên PyTorch) |
| LLM | Gemini API (gói miễn phí giai đoạn đầu), gọi qua lớp bọc có thể thay đổi |
| Quản lý mã nguồn | Git, GitHub |

## 4. Kiến trúc và luồng RAG

```text
Flutter app  <--HTTP/JSON-->  FastAPI backend  --->  PostgreSQL (tài khoản, tài liệu, quiz, thẻ, kế hoạch)
                                    |
                                    +--->  ChromaDB (vector các đoạn văn)
                                    |
                                    +--->  lớp bọc LLM --->  Gemini API
```

```text
TẢI LÊN:  PDF -> tách chữ -> chia đoạn (chunk) -> embedding -> lưu ChromaDB (kèm tên tài liệu, số trang)
HỎI ĐÁP:  câu hỏi -> embedding -> tìm k đoạn gần nhất -> ghép vào prompt -> LLM -> câu trả lời kèm số trang
```

Điểm thiết kế chính:

- Mọi lời gọi LLM đi qua một lớp bọc duy nhất. Tên model nằm trong `.env`, có model dự phòng, và có kiểm tra khi khởi động.
- Tên model embedding được ghi vào chỉ mục. Vector của hai model khác nhau không so sánh được, nên đổi model thì phải đánh chỉ mục lại.
- Không dùng ngưỡng điểm cố định để lọc đoạn liên quan. Hệ thống lấy k đoạn gần nhất và dùng chỉ dẫn trong prompt để LLM từ chối khi tài liệu không có đáp án.

## 5. Cấu trúc thư mục

```text
ai-studymate/
├── backend/                  # FastAPI
│   ├── app/
│   │   ├── main.py           # điểm khởi động
│   │   ├── core/             # cấu hình, bảo mật (JWT), kết nối DB
│   │   ├── models/           # bảng PostgreSQL (SQLAlchemy)
│   │   ├── schemas/          # định dạng dữ liệu vào/ra (Pydantic)
│   │   ├── routers/          # auth, documents, chat, summary, quiz, flashcards, planner, progress
│   │   ├── services/         # logic nghiệp vụ
│   │   └── rag/              # pdf_loader, chunker, embedder, vector_store, retriever, llm_client, prompts
│   ├── tests/
│   ├── .env.example
│   └── requirements.txt
├── mobile/                   # Flutter
│   └── lib/
│       ├── core/             # theme, hằng số, http client, lưu token
│       ├── data/             # models và repositories gọi API
│       └── features/         # auth, chat_pdf, summary, quiz, flashcards, planner, progress
├── landing/                  # trang giới thiệu sản phẩm
├── docs/                     # sơ đồ kiến trúc, ERD, báo cáo, ảnh demo
├── rag_experiments/          # script thử RAG ở tháng 1
├── .gitignore
└── README.md
```

## 6. Yêu cầu hệ thống

- Python 3.10 trở lên (đề xuất)
- PostgreSQL
- Flutter SDK và Android Studio (từ tháng 3)
- Git
- Khoảng vài trăm MB trống cho model embedding tải về lần đầu
- Khóa API của Google AI Studio (lấy miễn phí, không cần thẻ)

## 7. Hướng dẫn cài đặt và chạy

### 7.1 Lấy mã nguồn

```bash
git clone <địa chỉ repo của bạn>
cd ai-studymate
```

### 7.2 Thử nghiệm RAG (tháng 1)

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate    Mac/Linux: source .venv/bin/activate
pip install sentence-transformers chromadb pymupdf pydantic-settings google-genai
cd rag_experiments
python rag_core.py index duong_dan/tai_lieu.pdf
python rag_core.py ask "câu hỏi của bạn"
```

Cần tạo file `.env` theo mục 8 trước khi chạy lệnh `ask`. Lệnh `index` không cần khóa API.

### 7.3 Backend (từ tháng 2, dự kiến)

```bash
cd backend
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Kiểm tra: mở `http://127.0.0.1:8000/health`, kết quả mong đợi là `{"status": "ok"}`.

### 7.4 Ứng dụng di động (từ tháng 3, dự kiến)

```bash
cd mobile
flutter create .
flutter run
```

## 8. Cấu hình môi trường

Sao chép `backend/.env.example` thành `.env` và điền giá trị thật. **Không bao giờ đưa file `.env` lên GitHub.**

| Biến | Ý nghĩa |
|---|---|
| `LLM_PROVIDER` | Nhà cung cấp LLM (hiện chỉ `gemini`) |
| `LLM_MODEL` | Tên model chính, copy từ Google AI Studio, không viết cứng trong code |
| `LLM_FALLBACK_MODEL` | Model dự phòng, có thể để trống |
| `GEMINI_API_KEY` | Khóa API, giữ bí mật |
| `EMBED_MODEL` | Model embedding |
| `DATABASE_URL` | Chuỗi kết nối PostgreSQL |
| `JWT_SECRET` | Chuỗi bí mật ký token đăng nhập |

## 9. API chính (dự kiến)

```text
POST /auth/register, /auth/login
POST /documents                  tải PDF lên và xử lý RAG
GET  /documents                  DELETE /documents/{id}
POST /documents/{id}/chat
POST /documents/{id}/summary
POST /documents/{id}/quiz        GET /quizzes/{id}        POST /quizzes/{id}/attempts
POST /documents/{id}/flashcards  GET /decks/{id}          POST /flashcards/{id}/review
CRUD /study-tasks
GET  /progress
```

## 10. Trạng thái và lộ trình

| Giai đoạn | Nội dung | Trạng thái |
|---|---|---|
| Tháng 1 | RAG bằng Python thuần: đọc PDF, chia đoạn, embedding, ChromaDB, hỏi đáp | Đang thực hiện: đã chạy phần truy xuất, đang nối LLM |
| Tháng 2 | FastAPI, PostgreSQL, đăng nhập; Summary, Quiz, Flashcards | Chưa bắt đầu |
| Tháng 3 | Ứng dụng Flutter bản đầu | Chưa bắt đầu |
| Tháng 4 | Hoàn thiện tính năng, Planner, Progress, đưa backend lên máy chủ | Chưa bắt đầu |
| Tháng 5 | Giao diện, thử với người dùng thật, landing page, video demo, tài liệu | Chưa bắt đầu |

## 11. Giới hạn, bảo mật và thông tin dự án

**Giới hạn hiện tại**

- Chỉ hỗ trợ PDF có chữ thật, chưa đọc được PDF scan thành ảnh.
- Chia đoạn theo ký tự và theo từng trang nên có thể cắt giữa câu hoặc tách một ý nằm vắt qua hai trang.
- Chất lượng tìm kiếm mới thử trên một PDF nhỏ, chưa có số liệu đánh giá trên nhiều tài liệu.

**Bảo mật**

- Không đưa `.env`, khóa API hoặc dữ liệu cá nhân lên repo (đã có trong `.gitignore`).
- Gói miễn phí của Gemini API có thể cho phép nhà cung cấp dùng nội dung gửi lên để cải thiện sản phẩm. Giai đoạn phát triển chỉ dùng tài liệu học thông thường, và cần chuyển sang gói trả phí trước khi cho người dùng thật sử dụng.
- Phát hành lên Google Play cần tài khoản nhà phát triển, chính sách quyền riêng tư và có thể có thời gian thử nghiệm kín. Cần kiểm tra quy định hiện hành trên trang chính thức.

**Thông tin dự án**

- Tác giả: Nguyễn Lương Huynh, sinh viên năm 3 ngành Data Science và AI, ĐH GTVT TP.HCM
- Giấy phép: chưa chọn
