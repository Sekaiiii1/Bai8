# Bài 8 - Triển khai FastAPI + Gemini + PostgreSQL lên Vercel

Bài này đóng gói nguyên mã nguồn Bài 7 trong thư mục `Bai8`, thêm cấu hình Vercel và quy tắc Git để không đưa thông tin bí mật lên GitHub. Ứng dụng dùng Gemini để tóm tắt, lưu tác vụ trong Supabase PostgreSQL và triển khai FastAPI lên Vercel.

## 1. Tạo PostgreSQL trên Supabase

1. Mở [Supabase](https://supabase.com/), đăng nhập và tạo project mới. Chọn Singapore nếu có trong danh sách Region.
2. Đặt mật khẩu cơ sở dữ liệu, lưu lại ở nơi an toàn.
3. Trong project, chọn **Connect** và lấy URI ở mục **Transaction pooler**. Dùng đúng host và cổng `6543`; username của shared pooler thường có dạng `postgres.<PROJECT_REF>`. Lấy nguyên chuỗi từ dashboard, không tự đoán hostname.
4. Thay password placeholder trong chuỗi bằng mật khẩu database. Nếu mật khẩu có ký tự dành riêng trong URL, mã hóa URL ký tự đó.

Transaction pooler dùng cho kết nối serverless. Xem [Supabase: kết nối PostgreSQL](https://supabase.com/docs/guides/database/connecting-to-postgres) và [Supabase: SQLAlchemy](https://supabase.com/kb/troubleshooting/using-sqlalchemy-with-supabase-FUqebT).

## 2. Cấu hình chạy thử trên máy

Mở PowerShell:

```powershell
cd "C:\Users\My Laptop\Desktop\ungdungAI\Bai8"
Copy-Item .env.example .env
notepad .env
```

Điền ba biến trong `.env` bằng giá trị thật của bạn:

```text
DATABASE_URL=postgresql://postgres.PROJECT_REF:DATABASE_PASSWORD@POOLER_HOST:6543/postgres
LLM_API_KEY=YOUR_GEMINI_API_KEY
LLM_MODEL=gemini-2.5-flash
```

Tạo môi trường ảo, cài thư viện và chạy ứng dụng:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
fastapi dev main.py
```

Nếu PowerShell chặn kích hoạt môi trường ảo, chạy lệnh dưới đây rồi kích hoạt lại:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.venv\Scripts\Activate.ps1
```

Mở http://127.0.0.1:8000/, gửi một đoạn văn bản, chờ trang task tự cập nhật. Sau đó vào Supabase **Table Editor** để kiểm tra bảng `summary_tasks`.

## 3. Đẩy mã nguồn lên GitHub

Tạo repository mới trên [GitHub](https://github.com/new). Có thể đặt tên `fastapi-ai-bai8`. Nếu chọn tạo repository rỗng, bỏ qua README và `.gitignore` tự sinh để dùng file `.gitignore` đã có trong dự án.

Trong PowerShell, tại thư mục `Bai8`:

```powershell
git init
git status
```

Trước khi `git add`, xác nhận `.env` và `.venv/` không xuất hiện trong danh sách file được Git theo dõi. Sau đó thay URL bằng repository của bạn:

```powershell
git add .
git commit -m "Bai 8: Deploy FastAPI + Gemini + Supabase len Vercel"
git branch -M main
git remote add origin https://github.com/<ten-cua-ban>/fastapi-ai-bai8.git
git push -u origin main
```

Nếu đã tạo GitHub repository có README hoặc file khác, hãy làm theo URL và hướng dẫn GitHub hiển thị cho repository đó.

## 4. Deploy bằng Vercel Dashboard

1. Đăng nhập [Vercel](https://vercel.com/) bằng GitHub và chọn **Add New → Project**.
2. Import repository `fastapi-ai-bai8`.
3. Đặt **Root Directory** là `./` nếu repository chỉ chứa nội dung thư mục `Bai8`. Nếu đưa cả thư mục bài tập lên cùng repository, đặt Root Directory thành `Bai8`.
4. Thêm các Environment Variables sau cho Production (và Preview nếu cần):

   | Name | Value |
   | --- | --- |
   | `DATABASE_URL` | URI Supabase Transaction Pooler đã kiểm tra, cổng `6543` |
   | `LLM_API_KEY` | API key Gemini của bạn |
   | `LLM_MODEL` | `gemini-2.5-flash` |

5. Chọn **Deploy**. Khi hoàn tất, mở deployment URL dạng `https://<ten-du-an>.vercel.app`.

Vercel đọc cấu hình từ `vercel.json`; hiện Vercel cũng hỗ trợ tự phát hiện FastAPI ở `main.py`. Xem [Vercel: FastAPI](https://vercel.com/docs/frameworks/backend/fastapi) và [Vercel: Environment Variables](https://vercel.com/docs/environment-variables). Nếu cập nhật Environment Variables, tạo deployment mới để các giá trị mới có hiệu lực.

## 5. Kiểm tra production và cập nhật

1. Mở URL Vercel, gửi văn bản thử và chờ kết quả trên trang `/tasks/{id}`.
2. Kiểm tra **Supabase → Table Editor → `summary_tasks`** để xem input và kết quả.
3. Nếu gặp lỗi, xem **Vercel Dashboard → Project → Logs**; kiểm tra đủ ba biến môi trường và xác nhận URI database dùng đúng Transaction Pooler.
4. Mỗi lần sửa mã nguồn, cập nhật GitHub để Vercel tự tạo deployment mới:

```powershell
git add .
git commit -m "Cap nhat bai 8"
git push
```

## 6. Deploy bằng Vercel CLI (tùy chọn)

Cài Node.js trước, sau đó mở Terminal tại `Bai8`:

```powershell
npx vercel login
npx vercel
npx vercel --prod
```

Lần đầu, CLI sẽ yêu cầu liên kết hoặc tạo project. Thêm các biến môi trường trong Vercel Dashboard trước khi deploy Production. Không dán API key hay mật khẩu vào chat hoặc commit chúng vào Git.

## Lỗi thường gặp

- **Lỗi 500 / `FUNCTION_INVOCATION_FAILED`:** xem Logs của Vercel; kiểm tra `DATABASE_URL`, `LLM_API_KEY` và việc deploy lại sau khi thay biến.
- **Không kết nối được database / hết connection:** kiểm tra host, username và cổng `6543` từ Transaction Pooler.
- **Sai host hoặc port:** copy lại URI đầy đủ từ Supabase Connect; đừng tự ghép hostname.
- **`.env` xuất hiện trong Git:** dừng trước `git push`, bỏ file khỏi staging (`git rm --cached .env` nếu đã stage), tạo lại key/mật khẩu nếu đã bị đẩy lên remote, rồi cập nhật biến môi trường an toàn.
- **Tác vụ lâu hoặc vẫn `running`:** kiểm tra Logs; Gemini cần có API key hợp lệ và request phải hoàn thành trong giới hạn thời gian function của gói Vercel.
