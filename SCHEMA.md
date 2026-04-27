# Law-Wiki Bidding - Schema

**Domain:** Luật Đấu thầu Việt Nam (Bidding Law)

## Entity Types

### Primary Entities
- **Law** - Văn bản luật (Luật 22/2023, 57/2024, 90/2025)
- **Decree** - Nghị định hướng dẫn (Nghị định 24/2024)
- **Circular** - Thông tư (Thông tư 05/2024)
- **Article** - Điều luật (Điều 3, Điều 4, ...)
- **Concept** - Khái niệm pháp lý (Chủ đầu tư, Nhà thầu, ...)
- **Procedure** - Thủ tục hành chính (Đăng ký, Tổ chức đấu thầu, ...)
- **Form** - Mẫu biểu (HSMT, HSDT, ...)

### Secondary Entities
- **Agency** - Cơ quan nhà nước (Bộ Kế hoạch & Đầu tư, Quốc hội, ...)
- **Organization** - Tổ chức (Doanh nghiệp, Hợp tác xã, ...)
- **Person** - Vai trò cá nhân (Chuyên gia, Đại diện pháp luật, ...)

## Relationship Types

### Structural
- **contains** - Luật chứa Điều, Chương chứa Điều
- **part_of** - Điều thuộc Chương, Khoản thuộc Điều

### Legal
- **supersedes** - Thay thế (Luật 2023 thay thế Luật 2013)
- **amends** - Sửa đổi (Luật 57/2024 sửa đổi Luật 22/2023)
- **implements** - Thực thi (Nghị định thực thi Luật)
- **guides** - Hướng dẫn (Thông tư hướng dẫn Nghị định)

### Semantic
- **defines** - Định nghĩa (Điều 4 định nghĩa "Chủ đầu tư")
- **cites** - Trích dẫn (Điều X trích dẫn Điều Y)
- **related_to** - Liên quan (Khái niệm A liên quan Khái niệm B)
- **applies_to** - Áp dụng cho (Nguyên tắc áp dụng cho Chủ đầu tư)
- **requires** - Yêu cầu (Thủ tục yêu cầu Mẫu biểu)

### Comparison
- **conflicts_with** - Mâu thuẫn (Điều cũ vs Điều mới)
- **similar_to** - Tương tự (Phương thức A tương tự Phương thức B)
- **differs_from** - Khác biệt (Luật 2023 khác Luật 2013)

## Tags

### Status Tags
- `#active` - Đang hiệu lực
- `#superseded` - Đã bị thay thế
- `#draft` - Dự thảo
- `#pending` - Chờ hiệu lực

### Content Tags
- `#đấu-thầu` - Đấu thầu
- `#mua-sắm-công` - Mua sắm công
- `#hợp-đồng` - Hợp đồng
- `#giám-sát` - Giám sát
- `#xử-phạt` - Xử phạt
- `#thủ-tục` - Thủ tục

### Method Tags
- `#rộng-rãi` - Đấu thầu rộng rãi
- `#hạn-chế` - Đấu thầu hạn chế
- `#chỉ-định` - Chỉ định thầu

### Actor Tags
- `#chủ-đầu-tư` - Chủ đầu tư
- `#nhà-thầu` - Nhà thầu
- `#cơ-quan-quản-lý` - Cơ quan quản lý

## Directory Structure

```
law-wiki-bidding/
├── SCHEMA.md              # This file
├── config.yaml            # Wiki configuration
├── README.md              # Overview
├── GUIDE.md               # Usage guide
├── raw/                   # Source documents
│   └── luat-dau-thau-22-25-90.md
├── wiki/                  # Wiki pages
│   ├── INDEX.md          # Main index
│   ├── LOG.md            # Change log
│   ├── laws/             # Văn bản luật
│   ├── articles/         # Các điều luật
│   ├── concepts/         # Khái niệm pháp lý
│   ├── procedures/       # Thủ tục hành chính
│   ├── entities/         # Thực thể (cơ quan, tổ chức)
│   ├── comparisons/      # So sánh điều luật
│   └── queries/          # Kết quả truy vấn
└── outputs/              # Báo cáo, phân tích
```

## Naming Conventions

### Files
- Laws: `luat-{ten-luat}-{nam}.md` (e.g., `luat-dau-thau-2023.md`)
- Articles: `dieu-{so}-{ten-ngan-gon}.md` (e.g., `dieu-3-nguyen-tac.md`)
- Concepts: `{ten-khai-niem}.md` (kebab-case, e.g., `chu-dau-tu.md`)
- Procedures: `thu-tuc-{ten}.md` (e.g., `thu-tuc-dang-ky.md`)
- Entities: `{loai}-{ten}.md` (e.g., `co-quan-bo-ke-hoach.md`)
- Comparisons: `so-sanh-{topic}.md` (e.g., `so-sanh-phuong-thuc.md`)
- Queries: `query-{date}-{topic}.md` (e.g., `query-2026-04-27-chi-dinh-thau.md`)

### Wiki Links
- Use `[[filename]]` without extension
- Example: `[[dieu-3-nguyen-tac]]`, `[[chu-dau-tu]]`

## Frontmatter Template

### Law
```yaml
---
name: "Tên luật"
type: "law"
code: "Số hiệu"
effective_date: YYYY-MM-DD
status: "active|superseded|pending"
tags: [tag1, tag2]
---
```

### Article
```yaml
---
name: "Điều X: Tên"
type: "article"
law: "[[luat-dau-thau-2023]]"
chapter: "Chương Y"
status: "active|amended"
tags: [tag1, tag2]
---
```

### Concept
```yaml
---
name: "Tên khái niệm"
type: "concept"
defined_in: "[[dieu-X-ten]]"
tags: [tag1, tag2]
---
```

### Entity
```yaml
---
name: "Tên thực thể"
type: "entity"
entity_type: "agency|organization|person"
role: "Vai trò"
tags: [tag1, tag2]
---
```

### Comparison
```yaml
---
name: "So sánh: Topic"
type: "comparison"
compares: ["[[item1]]", "[[item2]]"]
tags: [tag1, tag2]
---
```

### Query
```yaml
---
name: "Query: Topic"
type: "query"
date: YYYY-MM-DD
question: "Câu hỏi gốc"
tags: [tag1, tag2]
---
```

## Content Structure

### Standard Sections

**Law pages:**
1. Tóm tắt
2. Thay đổi chính (nếu có sửa đổi)
3. Cấu trúc
4. Điều quan trọng
5. Khái niệm chính
6. Văn bản liên quan
7. Nguồn

**Article pages:**
1. Nội dung chính
2. Giải thích
3. Ví dụ áp dụng
4. Điều liên quan
5. Tham khảo

**Concept pages:**
1. Định nghĩa
2. Vai trò/Chức năng
3. Quyền hạn
4. Trách nhiệm
5. Điều kiện (nếu có)
6. Xử lý vi phạm (nếu có)
7. Tham khảo

**Entity pages:**
1. Giới thiệu
2. Vai trò trong đấu thầu
3. Thẩm quyền
4. Văn bản liên quan
5. Liên hệ (nếu có)

**Comparison pages:**
1. Tổng quan
2. Bảng so sánh
3. Phân tích chi tiết
4. Kết luận
5. Tham khảo

**Query pages:**
1. Câu hỏi
2. Trả lời ngắn gọn
3. Giải thích chi tiết
4. Điều luật liên quan
5. Ví dụ
6. Nguồn

## Cross-Reference Guidelines

1. **Minimum 3 wiki-links** per page
2. **Bidirectional links** - nếu A link đến B, B nên link lại A
3. **Context-aware links** - link đến pages liên quan trực tiếp
4. **Avoid orphan pages** - mọi page phải được link từ ít nhất 1 page khác
5. **Update INDEX.md** khi tạo page mới

## Quality Standards

- **Minimum length**: 500 characters
- **Maximum length**: 5000 characters (split nếu quá dài)
- **Language**: Tiếng Việt (Vietnamese)
- **Tone**: Formal, legal
- **Citations**: Luôn trích dẫn điều luật gốc
- **Examples**: Ít nhất 1 ví dụ thực tế cho mỗi concept/procedure

## Maintenance

- **Weekly**: Run `/llm-wiki lint` để check broken links, orphans
- **Monthly**: Review và update pages theo văn bản mới
- **Quarterly**: Gap analysis - tìm concepts/procedures còn thiếu
- **Yearly**: Major restructure nếu có luật mới thay thế

---

**Version:** 1.0  
**Created:** 2026-04-27  
**Last updated:** 2026-04-27
