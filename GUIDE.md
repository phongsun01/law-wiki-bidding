# Hướng dẫn Phase 1: Setup Law-Wiki Đấu thầu

## ✅ Đã hoàn thành

Bạn đã có:
- ✅ Cấu trúc thư mục (raw/, wiki/, outputs/)
- ✅ Config file (config.yaml)
- ✅ INDEX.md template
- ✅ 1 law page (Luật Đấu thầu 2023)
- ✅ 2 article pages (Điều 3, 4)
- ✅ 2 concept pages (Chủ đầu tư, Nhà thầu)
- ✅ LOG.md
- ✅ README.md

**Location:** `/Users/xitrum/law-wiki-dau-thau/`

---

## Bước tiếp theo: Xem kết quả

### Option 1: Obsidian (Recommended)

```bash
# 1. Mở Obsidian
# 2. File → Open vault
# 3. Chọn folder: /Users/xitrum/law-wiki-dau-thau/wiki/
# 4. Xem INDEX.md
# 5. Click vào [[luat-dau-thau-2023]]
# 6. Nhấn Cmd+G để xem Graph View
```

**Graph View sẽ hiện:**
```
[luat-dau-thau-2023] ← trung tâm
    ↓
[dieu-3-nguyen-tac]
    ↓
[chu-dau-tu] ← → [nha-thau]
    ↓
[dieu-4-phuong-thuc]
```

### Option 2: Terminal

```bash
cd ~/law-wiki-dau-thau/wiki
cat INDEX.md
cat laws/luat-dau-thau-2023.md
```

### Option 3: VSCode

```bash
code ~/law-wiki-dau-thau
# Mở INDEX.md
# Cmd+Click vào [[links]] để navigate
```

---

## Test queries (thủ công)

### Query 1: "Khi nào được chỉ định thầu?"

**Đọc:** `articles/dieu-4-phuong-thuc.md` → phần "3. Chỉ định thầu"

**Kết quả:**
- Khẩn cấp (thiên tai)
- Độc quyền (1 nhà thầu duy nhất)
- Bổ sung hợp đồng (< 20%)
- Đấu thầu thất bại 2 lần
- Giá trị nhỏ (< 500 triệu - 1 tỷ)

### Query 2: "Chủ đầu tư có quyền gì?"

**Đọc:** `concepts/chu-dau-tu.md` → phần "Quyền hạn"

**Kết quả:**
- Quyết định phương thức đấu thầu
- Phê duyệt kết quả
- Ký kết hợp đồng
- Yêu cầu bảo đảm
- Đơn phương chấm dứt hợp đồng

### Query 3: "6 nguyên tắc đấu thầu là gì?"

**Đọc:** `articles/dieu-3-nguyen-tac.md`

**Kết quả:**
1. Công khai, minh bạch
2. Cạnh tranh
3. Công bằng, không phân biệt đối xử
4. Trách nhiệm giải trình
5. Hiệu quả kinh tế
6. Tuân thủ pháp luật

---

## Phase 2: Bổ sung nội dung (nếu muốn tiếp tục)

### Cách tạo thêm pages

**Ví dụ: Tạo Điều 5 - Hình thức đấu thầu**

```bash
cd ~/law-wiki-dau-thau/wiki/articles
```

**Copy template từ Điều 4:**
```bash
cp dieu-4-phuong-thuc.md dieu-5-hinh-thuc.md
```

**Edit nội dung:**
```markdown
---
law: "Luật Đấu thầu 2023"
article: 5
chapter: "I"
type: "article"
tags: [hình-thức, đấu-thầu]
---

# Điều 5: Hình thức đấu thầu

**Thuộc:** [[luat-dau-thau-2023]] - Chương I

## Nội dung

Có 3 hình thức đấu thầu:

### 1. Đấu thầu một giai đoạn một túi hồ sơ
- Nộp HSDT 1 lần
- Đánh giá kỹ thuật + tài chính cùng lúc
- Nhanh nhất (30-45 ngày)

### 2. Đấu thầu một giai đoạn hai túi hồ sơ
- Nộp 2 túi: kỹ thuật + tài chính
- Mở túi kỹ thuật trước
- Chỉ mở túi tài chính của nhà thầu đạt kỹ thuật

### 3. Đấu thầu hai giai đoạn
- Giai đoạn 1: Đề xuất kỹ thuật
- Giai đoạn 2: Hoàn thiện + báo giá
- Dùng cho gói thầu phức tạp

## Liên quan
- [[dieu-4-phuong-thuc]] - Phương thức
- [[dieu-25-ho-so-moi-thau]] - HSMT quy định hình thức
```

**Cập nhật INDEX.md:**
```markdown
### Chương I: Quy định chung
- [[dieu-3-nguyen-tac]]
- [[dieu-4-phuong-thuc]]
- [[dieu-5-hinh-thuc]] ← thêm dòng này
```

**Ghi LOG.md:**
```markdown
## 2026-04-27 (tiếp)

### Bổ sung Articles
- `articles/dieu-5-hinh-thuc.md` - 3 hình thức đấu thầu

**Thống kê:**
- Total pages: 6 (+1)
```

---

## Checklist hoàn thành Phase 1

- [x] Setup structure
- [x] Create config.yaml
- [x] Create INDEX.md
- [x] Create 1 law page
- [x] Create 2 article pages
- [x] Create 2 concept pages
- [x] Create LOG.md
- [x] Create README.md
- [x] Test navigation (Obsidian/VSCode)
- [ ] **Bạn đang ở đây** → Xem kết quả trong Obsidian

---

## Tổng kết Phase 1

**Thời gian:** ~30 phút  
**Kết quả:** 5 wiki pages với cross-references  
**Graph:** 5 nodes, ~15 edges  
**Coverage:** 22% (5/23 pages dự kiến)

**Bước tiếp theo:**
1. Mở Obsidian → xem graph
2. Test queries thủ công
3. Quyết định có tiếp tục Phase 2 không

**Nếu hài lòng với MVP:**
- Có thể dừng ở đây
- Đã đủ để hiểu cách hoạt động
- Có template để mở rộng sau

**Nếu muốn tiếp tục:**
- Tạo thêm 18 pages (xem LOG.md)
- Mỗi page ~15-20 phút
- Tổng ~6-8 giờ cho full wiki

---

**Phase 1 hoàn thành!** 🎉

Location: `/Users/xitrum/law-wiki-dau-thau/`
