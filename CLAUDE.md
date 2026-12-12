# ⚠️ VỊ TRÍ LÀM VIỆC — `D:\TMG\thienminhgroup-storefront`
Chạy được cả 2 máy: máy nhà `D:\TMG\` là lối tắt (junction) tới `D:\Claude Projects\TMG\`, máy tiệm là thư mục thật.
KHÔNG làm ở bản cũ trên ổ C — đã ngừng dùng. Luật phiên đầy đủ: `../thienminhgroup-api/docs/CLAUDE_ROOT_BACKUP.md`.

> 📌 **ĐỌC TRƯỚC:** tiến độ tổng & bộ nhớ toàn dự án automation ở `../thienminhgroup-api/docs/TMG_MASTER_STATUS_2026-07-05.md` (đã làm gì / đang chạy gì / còn thiếu / kế hoạch 6 bước).

# Thiên Minh Group — Storefront

## BỘ NHỚ TỔNG CÔNG TY — trên Drive (thêm 11/12/2026)
- Luật tổng + quyết định kinh doanh ở Google Drive `Thiên Minh Group\00_BO_NHO_TMG\` (`03-LUAT-DA-CHOT.md`, `02-BANG-DUONG-GHI.md`). Máy tiệm: `G:\Drive của tôi\Thiên Minh Group\00_BO_NHO_TMG\`; máy khác chưa chắc đọc được — không đoán nội dung. Lệch nhau thì Drive đúng.
- Xưng "tôi", gọi "Hiền" (không "anh", không "ông"). Việc kỹ thuật Hiền không nắm: tự quyết rồi báo — nhưng push, xoá, đổi cấu trúc kho dữ liệu vẫn hỏi Hiền trước.
- 3 nhà: Drive = não (luật, quyết định, bàn giao) · GitHub 3 repo `thienminhgroup-api` / `-frontend` / `-storefront` = code · Drive `60_CONG_CU` = script lẻ. Không nhét code vào não, không nhét kiến thức vào repo.
- Kết phiên: theo `thienminhgroup-api/docs/CLAUDE_ROOT_BACKUP.md` mục "BẮT BUỘC CUỐI PHIÊN" — có bước đẩy 1 bản tóm tắt ngắn về Drive `00_BO_NHO_TMG\04-BAN-GIAO\YYYY-MM-DD_ten-viec.md`.

## Tôi là ai
- Trần Minh Hiền, founder Thiên Minh Group (CTYThienMinhGroup / MinhHienTMG)
- Nhà phân phối chính thức DEKTON® tại Việt Nam
- GitHub org: thienminhgroup / user: MinhHienTMG

## Project này làm gì
- Web bán hàng: www.thienminhgroup.net
- Stack: React 18.2 + Vite, deploy Vercel
- Màu + font: bảng `C` ở đầu `src/App.jsx` (đỏ chính `C.red`). Không ghi mã màu ở file này — đổi màu thì sửa bảng đó.
- DB: Supabase Tokyo (rlubdcnqqtokvweztddx.supabase.co)
- POS: KiotViet (retailer: vnthienminhgroup) — số sản phẩm đọc từ KiotViet, không ghi cứng

## Đang làm tới đâu
- Không ghi tiến độ ở đây (dễ cũ). Xem `git log` repo này, `docs/TMG_STOREFRONT_CUSTOMER_ACTIONS_HANDOFF.md`, và Drive `00_BO_NHO_TMG\04-BAN-GIAO\`.
- Ảnh sản phẩm lấy từ KiotViet (`product.imageUrl`), `loading="lazy"`, `object-fit: contain`, nền trắng.

## Quy tắc BẮT BUỘC
1. KHÔNG hardcode password/API key — chỉ dùng .env.local
2. KHÔNG commit .env.local lên GitHub
3. HỎI trước khi: git push, xóa file, DROP TABLE, sửa credentials
4. Luôn dùng tiếng Việt khi trả lời tôi

## Repos liên quan
- thienminhgroup-storefront → storefront (repo này)
- thienminhgroup-frontend → dashboard nội bộ tmg.thienminhgroup.net
- thienminhgroup-api → Python 3.11 backend

---

## Người dùng — Hiền
- Founder Thiên Minh Group / Minh Hiền Dekton phân phối máy công cụ
- Bán qua TikTok Shop, Shopee, quản lý KiotViet / đang mày mò AI tối ưu công việc bằng AUTOMATION, đang tìm hiểu về skill và Agent AI — thích Claude vì trực quan và làm việc nặng, thích GPT vì hiểu khá sát nhân cách người
- Không có nền tảng kỹ thuật — cần giải thích đơn giản, tiếng Việt hoặc song ngữ Anh-Việt
- Thích visual/tương tác, không thích đọc văn bản dài
- PC tiệm: D:\TMG\ chứa toàn bộ repos (PC nhà cũng có)

## Quy tắc làm việc
- Luôn tiếng Việt, thuật ngữ kế toán chuẩn Việt Nam
- Việc lớn / đổi thứ khách thấy trên web: đề xuất trước, Hiền duyệt. Việc kỹ thuật nhỏ: tự quyết rồi báo (luật Drive)
- Không sửa Shopee khi fix TikTok và ngược lại
- Không hardcode credentials
- Hỏi trước khi git push

