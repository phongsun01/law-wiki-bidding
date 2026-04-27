# Law-Wiki: Luật Đấu thầu (Hợp nhất 2023-2024-2025)

Knowledge base về Luật Đấu thầu hợp nhất:
- Luật 22/2023/QH15 (ban hành 2023-06-19)
- Luật 57/2024/QH15 (sửa đổi 2024-11-29)
- Luật 90/2025/QH15 (sửa đổi 2025-06-25)

**Hiệu lực:** 2024-01-01

## Thay đổi quan trọng

### Luật 57/2024
- ❌ Doanh nghiệp NN không bắt buộc áp dụng (tự quyết nếu không dùng NSNN)
- 🔄 "Bên mời thầu" → "Chủ đầu tư" (thống nhất)
- ✅ ĐVSNCL tự chủ mở rộng

### Luật 90/2025
- ✅ Hợp tác xã được tham gia đấu thầu
- ✅ Nhà thầu nước ngoài không bắt buộc liên danh
- 🔄 Ngưỡng cổ phần: 30% → 20%

## Cấu trúc

```
law-wiki-bidding/
├── config.yaml              # Cấu hình wiki
├── README.md               # File này
├── raw/                    # Nguồn gốc (PDF, văn bản)
│   └── luat-dau-thau-22-25-90.md  # Luật hợp nhất
├── wiki/                   # Wiki pages
│   ├── INDEX.md           # Danh mục tổng
│   ├── LOG.md             # Lịch sử thay đổi
│   ├── laws/              # Văn bản luật
│   ├── articles/          # Các điều luật
│   ├── concepts/          # Khái niệm pháp lý
│   └── procedures/        # Thủ tục hành chính
└── outputs/               # Báo cáo, phân tích
```

## Nội dung hiện tại (Phase 1 - MVP)

### ✅ Đã hoàn thành (5 pages)

**Law:**
- [Luật Đấu thầu Hợp nhất](wiki/laws/luat-dau-thau-2023.md) - Hợp nhất 3 luật, thay đổi chính

**Articles:**
- [Điều 3: Nguyên tắc](wiki/articles/dieu-3-nguyen-tac.md) - 6 nguyên tắc cơ bản
- [Điều 4: Phương thức](wiki/articles/dieu-4-phuong-thuc.md) - Rộng rãi, hạn chế, chỉ định

**Concepts:**
- [Chủ đầu tư](wiki/concepts/chu-dau-tu.md) - Vai trò, quyền hạn, trách nhiệm
- [Nhà thầu](wiki/concepts/nha-thau.md) - Điều kiện, quyền lợi, nghĩa vụ

### 🔄 Cần bổ sung (18 pages)

Xem [LOG.md](wiki/LOG.md) để biết danh sách chi tiết.

## Cách sử dụng

### 1. Xem trong Obsidian (Recommended)

```bash
# Mở Obsidian
File → Open vault → Chọn folder: law-wiki-dau-thau/wiki/

# Xem graph view
Ctrl/Cmd + G
```

**Lợi ích:**
- Visual graph view (xem mối quan hệ giữa các điều luật)
- Click [[links]] để navigate
- Search toàn wiki
- Backlinks (xem điều nào trích dẫn điều này)

### 2. Đọc trực tiếp Markdown

```bash
cd law-wiki-dau-thau/wiki
cat INDEX.md  # Xem danh mục
```

### 3. Query với LLM (tương lai)

```bash
# Khi tích hợp với llm-wiki skill
/law-wiki query "Điều kiện để chỉ định thầu?"
/law-wiki query "So sánh đấu thầu rộng rãi vs hạn chế"
```

## Ví dụ sử dụng

### Câu hỏi 1: "Khi nào được chỉ định thầu?"

**Đọc:**
1. [Điều 4: Phương thức](wiki/articles/dieu-4-phuong-thuc.md)
2. Phần "3. Chỉ định thầu" → 5 điều kiện

**Trả lời:**
- Khẩn cấp (thiên tai, dịch bệnh)
- Độc quyền (chỉ 1 nhà thầu duy nhất)
- Bổ sung hợp đồng (< 20% giá trị gốc)
- Đấu thầu thất bại 2 lần
- Giá trị nhỏ (< 500 triệu - 1 tỷ)

### Câu hỏi 2: "Chủ đầu tư có trách nhiệm gì?"

**Đọc:**
1. [Chủ đầu tư](wiki/concepts/chu-dau-tu.md)
2. Phần "Trách nhiệm"

**Trả lời:**
- Tuân thủ 6 nguyên tắc đấu thầu
- Giải trình về quyết định lựa chọn nhà thầu
- Chịu trách nhiệm tài chính về hiệu quả sử dụng vốn
- Xử lý: phạt 50-100 triệu, kỷ luật, hoặc truy cứu hình sự

### Câu hỏi 3: "Nhà thầu cần điều kiện gì để dự thầu?"

**Đọc:**
1. [Nhà thầu](wiki/concepts/nha-thau.md)
2. Phần "Điều kiện tham gia"

**Trả lời:**
- Năng lực pháp lý (đăng ký kinh doanh, không bị cấm)
- Năng lực tài chính (doanh thu, vốn chủ sở hữu)
- Năng lực kỹ thuật (kinh nghiệm, chuyên gia, thiết bị)
- Bảo đảm dự thầu (1-3% giá gói thầu)

## Graph Relationships

```
[Luật Đấu thầu 2023]
    ↓ contains
[Điều 3: Nguyên tắc] ← applies_to ← [Chủ đầu tư]
    ↓ related_to                        ↓ manages
[Điều 4: Phương thức]                [Nhà thầu]
    ↓ defines                            ↓ submits
[Chỉ định thầu]                      [Hồ sơ dự thầu]
```

## Next Steps

### Phase 2: Bổ sung nội dung (1-2 tuần)

1. Tạo 8 articles còn lại (Điều 5, 15, 25, 30, 40, 45, 55, 60)
2. Tạo 7 concepts còn lại (Bên mời thầu, Quy trình, HSMT, HSDT...)
3. Tạo 3 procedures (Đăng ký, Tổ chức, Khiếu nại)

### Phase 3: Automation (tương lai)

1. OCR PDF Luật Đấu thầu 2023 → extract text
2. Auto-parse structure (Chương → Điều → Khoản)
3. Auto-create wiki pages
4. Extract cross-references tự động

### Phase 4: Integration (tương lai)

1. Tích hợp với llm-wiki skill
2. Query interface
3. Impact analysis (Điều X ảnh hưởng đến Điều Y)
4. Lint & gap detection

## Tips

**Khi viết thêm pages:**
1. Copy template từ pages hiện có
2. Luôn thêm frontmatter (---...---)
3. Thêm ít nhất 3 [[wiki-links]]
4. Cập nhật INDEX.md
5. Ghi LOG.md

**Naming convention:**
- Laws: `luat-ten-luat-nam.md`
- Articles: `dieu-X-ten-ngan-gon.md`
- Concepts: `ten-khai-niem.md` (kebab-case)
- Procedures: `thu-tuc-ten.md`

## Nguồn tham khảo

- [Luật Đấu thầu 2023 - Cổng TTĐT Quốc hội](https://quochoi.vn)
- [Nghị định 24/2024/NĐ-CP](https://thuvienphapluat.vn)
- [Hệ thống mạng đấu thầu quốc gia](https://muasamcong.mpi.gov.vn)

---

**Tạo:** 2026-04-27  
**Cập nhật:** 2026-04-27  
**Version:** 1.0 (Phase 1 MVP)
