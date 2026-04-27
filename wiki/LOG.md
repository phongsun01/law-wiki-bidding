# Law-Wiki Bidding - Change Log

## 2026-04-27 (Update 3)

### Cải thiện cấu trúc wiki theo góp ý Hermes

**Thêm mới:**

1. **SCHEMA.md:**
   - Định nghĩa entity types: Law, Decree, Circular, Article, Concept, Procedure, Form, Agency, Organization, Person
   - Relationship types: 13 loại (contains, supersedes, amends, cites, defines, implements, related_to, applies_to, requires, conflicts_with, similar_to, differs_from)
   - Tags system: status, content, method, actor tags
   - Naming conventions cho files
   - Frontmatter templates cho từng loại page
   - Quality standards (min 500 chars, max 5000 chars)

2. **Thư mục mới:**
   - `wiki/entities/` - Thực thể (cơ quan, tổ chức, người)
   - `wiki/comparisons/` - So sánh điều luật
   - `wiki/queries/` - Kết quả truy vấn

3. **Entity page:**
   - `entities/co-quan-bo-ke-hoach-dau-tu.md` - Bộ Kế hoạch và Đầu tư (MPI)
   - Vai trò: Cơ quan quản lý nhà nước về đấu thầu
   - Thẩm quyền: Phê duyệt, xử lý, hướng dẫn
   - Liên hệ: Website, hotline, email

4. **Comparison page:**
   - `comparisons/so-sanh-phuong-thuc.md` - So sánh 3 phương thức đấu thầu
   - Bảng so sánh 12 tiêu chí
   - Phân tích chi tiết từng phương thức
   - 5 tình huống thực tế
   - Quy trình phê duyệt
   - Rủi ro pháp lý

**Cập nhật:**
- INDEX.md: Thêm sections Entities, Comparisons, Queries
- Thống kê: 7 pages hoàn thành / 23 planned

**Tác động:**
- Cấu trúc wiki rõ ràng hơn với SCHEMA.md
- Hỗ trợ queries và comparisons
- Dễ mở rộng với entities (cơ quan, tổ chức)

---

## 2026-04-27 (Update 2)

### Cập nhật theo Luật hợp nhất

**Nguồn:**
- File hợp nhất: `raw/luat-dau-thau-22-25-90.md` (2342 dòng)
- Luật 22/2023/QH15 + Luật 57/2024/QH15 + Luật 90/2025/QH15

**Thay đổi chính:**

1. **Đổi tên project:**
   - `law-wiki-dau-thau` → `law-wiki-bidding`

2. **Cập nhật Law page:**
   - `laws/luat-dau-thau-2023.md` → Luật hợp nhất 2023-2024-2025
   - Thêm section "Thay đổi chính" với 2 lần sửa đổi
   - Bảng so sánh phiên bản

**Thay đổi nội dung chính:**

**Luật 57/2024:**
- Bỏ khoản 2 Điều 2: Doanh nghiệp NN tự quyết mua sắm
- Thay "Bên mời thầu" → "Chủ đầu tư" (thống nhất thuật ngữ)
- Mở rộng tự quyết cho ĐVSNCL tự chủ
- Nới lỏng bảo đảm cạnh tranh

**Luật 90/2025:**
- Thêm định nghĩa "Cơ quan có thẩm quyền"
- Thêm hợp tác xã, tổ hợp tác vào tư cách nhà thầu
- Nới lỏng liên danh quốc tế (không bắt buộc)
- Giảm ngưỡng cổ phần 30% → 20%

**Tác động:**
- Doanh nghiệp NN: linh hoạt hơn
- ĐVSNCL: tự chủ mở rộng
- Nhà thầu nước ngoài: dễ tham gia
- Hợp tác xã: được tham gia chính thức

**Thống kê:**
- Total pages: 5 (không đổi)
- Law page: cập nhật với 2 lần sửa đổi
- Cần review: 2 articles, 2 concepts (điều chỉnh theo luật mới)

---

## 2026-04-27 (Update 1)

### Phase 1: MVP Setup

**Cấu trúc wiki:**
- Tạo thư mục: raw/, wiki/{laws,articles,concepts,procedures}, outputs/
- Config: config.yaml với 3 topics, 7 entity types, 7 relationship types
- INDEX.md: Template với 23 pages dự kiến

**Nội dung đã tạo:**

1. **Law (1 page):**
   - `laws/luat-dau-thau-2023.md` - Luật chính, cấu trúc 9 chương, 100 điều

2. **Articles (2 pages):**
   - `articles/dieu-3-nguyen-tac.md` - 6 nguyên tắc đấu thầu cơ bản
   - `articles/dieu-4-phuong-thuc.md` - 3 phương thức: rộng rãi, hạn chế, chỉ định

3. **Concepts (2 pages):**
   - `concepts/chu-dau-tu.md` - Chủ đầu tư: vai trò, quyền hạn, trách nhiệm
   - `concepts/nha-thau.md` - Nhà thầu: điều kiện, quyền lợi, nghĩa vụ

**Cross-references:**
- Tất cả pages có [[wiki-links]] liên kết
- Mỗi page link đến 3-5 pages khác
- Tạo graph relationships

**Thống kê:**
- Total pages: 5 (1 law, 2 articles, 2 concepts)
- Target: 23 pages (18 còn lại)
- Coverage: ~22% hoàn thành

---

## Next Steps (Phase 2)

### Cần tạo thêm:

**Articles (8 pages):**
- dieu-5-hinh-thuc.md
- dieu-15-ke-hoach-lua-chon-nha-thau.md
- dieu-25-ho-so-moi-thau.md
- dieu-30-bao-dam-du-thau.md
- dieu-40-mo-thau.md
- dieu-45-danh-gia-ho-so.md
- dieu-55-dam-phan-hop-dong.md
- dieu-60-ky-ket-hop-dong.md

**Concepts (7 pages):**
- ben-moi-thau.md
- quy-trinh-dau-thau.md
- danh-gia-ho-so-du-thau.md
- dam-phan-hop-dong.md
- ho-so-moi-thau.md
- ho-so-du-thau.md
- bao-cao-ket-qua.md

**Procedures (3 pages):**
- thu-tuc-dang-ky-nha-thau.md
- thu-tuc-to-chuc-dau-thau.md
- thu-tuc-giai-quyet-khieu-nai.md
