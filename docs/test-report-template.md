# Template Báo Cáo Kết Quả Kiểm Thử

> Copy template này để tạo báo cáo cho mỗi lần test.
> Điền thông tin vào các mục `[...]`, xóa các hướng dẫn trong `> block quote`.

---

# 📋 Báo Cáo Kiểm Thử — [Tên Ứng Dụng]

**URL**: `[URL]`  
**Ngày test**: [DD/MM/YYYY HH:mm]  
**Người thực hiện**: Antigravity AI Agent  
**Tổng số test case**: [N]  
**Thời gian thực hiện**: ~[X] phút  

---

## 🏆 Bảng Điểm Tổng Hợp

> Điền từ `docs/test-requirements.md` và bằng chứng từ các phase test.

| # | Tiêu chí | Điểm tối đa | Điểm đạt | Ghi chú |
|---|----------|------------|---------|---------|
| 1 | Tính năng core hoạt động | X | X/X | [phase] |
| 2 | UI đúng trên 1080p | X | X/X | [phase] |
| 3 | Xử lý input rỗng/sai format | X | X/X | [phase] |
| 4 | Tính năng nâng cao | X | X/X | [phase] |
| 5 | Response time < 3 giây | X | X/X | [phase] |
| 6 | Thông báo lỗi thân thiện | X | X/X | [phase] |
| | **TỔNG** | **X** | **X/X** | |

**Ngưỡng PASS**: ≥ [X] điểm → Kết quả: **[PASS / FAIL]**

---

## 📌 Tổng Quan Ứng Dụng

> Mô tả ngắn: mục đích, đối tượng sử dụng, các vai trò chính.

[Mô tả ứng dụng]

**Vai trò người dùng**:
- [Vai trò 1]: [mô tả quyền hạn]
- [Vai trò 2]: [mô tả quyền hạn]

**Công nghệ (quan sát được)**: [ví dụ: FastAPI, Jinja2, FullCalendar.js]

---

## 🔍 Phase 1: Smoke Test

### Kết Quả Đăng Nhập
| Vai trò | Email | Login OK | Dashboard OK | Menu có sẵn |
|---------|-------|----------|--------------|-------------|
| [Vai trò] | [email] | ✅/❌ | ✅/❌ | [danh sách] |

### Các Trang Đã Kiểm Tra
| Trang | URL | Load OK | Ghi chú |
|-------|-----|---------|---------|
| [Trang] | [url] | ✅/❌ | |

### Tổng Quan CRUD
| Đối tượng | Tạo | Xem | Sửa | Xóa |
|----------|-----|-----|-----|-----|
| [Entity] | ✅/❌ | ✅/❌ | ✅/❌ | ✅/❌ |

### Tính Năng Nâng Cao Phát Hiện
| Tính năng | Hoạt động? | Ghi chú |
|-----------|-----------|---------|
| [Tính năng] | ✅/⚠️/❌ | |

---

## 🔬 Phase 2: Edge Cases & Fail Cases

### ⚠️ Kiểm Tra Sơ Bộ: Thuộc Tính `required` Trên Form
| Form | Có `required` trên input? | Rủi ro nếu thiếu |
|------|--------------------------|-----------------|
| Login | ❌ Không | Submit rỗng → gọi thẳng API → trang trắng JSON 422 |
| Tạo sự kiện | ✅ Có | Browser validation hoạt động bình thường |

### Form: [Tên Form]
| ID | Test Case | Input | Kết quả | Thông báo | Phân loại |
|----|-----------|-------|---------|-----------|-----------|
| EC01 | Submit rỗng hoàn toàn | rỗng | [kết quả] | [thông báo] | ✅/❌/⚠️/ℹ️ |
| EC02 | [test case] | [input] | | | |

### Điều Hướng & URL
| Test Case | URL thử | Kết quả | Phân loại |
|-----------|---------|---------|-----------|
| UUID hợp lệ, không tồn tại | /entity/0000... | Trang lỗi thân thiện | ✅ PASS |
| Route không tồn tại | /fake-page | JSON `{"detail":"Not Found"}` | ℹ️ INFO |

---

## 🔐 Phase 3: Bảo Mật & Phân Quyền

### Ma Trận Phân Quyền
| URL | Chưa đăng nhập | Role thấp | Role cao | Admin |
|-----|----------------|----------|---------|-------|
| [URL] | → /login ✅ | 403 ✅ | [kết quả] | 200 ✅ |

### Kiểm Tra XSS
| Payload | Trường test | Script chạy? | Layout vỡ? | Phân loại |
|---------|------------|-------------|-----------|-----------|
| `<script>alert('XSS')</script>` | [trường] | ❌ Không | ⚠️ Có (card overflow) | ⚠️ Medium |

### Kiểm Tra Lộ Thông Tin
| Tình huống | Có stack trace? | Có server info? | Phân loại |
|-----------|----------------|----------------|-----------|
| UUID không tồn tại | ❌ Không | ❌ Không | ✅ PASS |
| Route không tồn tại | ❌ Không | ❌ Không | ℹ️ JSON thuần |

---

## 🖥️ Phase 4: UI & Layout

### Desktop 1920×1080
| Trang | Layout OK | Vấn đề phát hiện |
|-------|-----------|-----------------|
| [Trang] | ✅/⚠️/❌ | [mô tả nếu có] |

### Mobile 375×812
| Trang | Layout OK | Vấn đề phát hiện |
|-------|-----------|-----------------|
| [Trang] | ✅/⚠️/❌ | |

---

## ⚡ Phase 5: Hiệu Năng

**Điều kiện test**: [loại mạng, DB bao nhiêu bản ghi, trạng thái cache]

| Thao tác | Thời gian thực tế | Đánh giá |
|----------|-----------------|---------|
| Đăng nhập | < 1s | 🟢 |
| Load danh sách | < 1s | 🟢 |
| Submit form | < 1s | 🟢 |
| [Thao tác khác] | [Xs] | 🟢/🟡/🔴 |

---

## 🐛 Tổng Hợp Lỗi

> Chỉ liệt kê lỗi đã xác minh bằng screenshot — không suy đoán.

| Mức độ | Vị trí | Mô tả | Bước tái hiện | Đề xuất sửa |
|--------|--------|-------|---------------|-------------|
| 🔴 Critical | | | | |
| 🟠 Medium | Quản lý sự kiện | Card bị vỡ layout khi tên > 150 ký tự — nút chức năng bị đẩy ra ngoài | Tạo sự kiện tên có `<script>` + 150 ký tự | CSS: `overflow: hidden; text-overflow: ellipsis` |
| 🟡 Minor | Trang đăng nhập | Submit rỗng chuyển trang sang JSON 422 trắng trơn | Click Đăng nhập khi để trống | Thêm `required` vào input email/password |
| ℹ️ UX | Mọi route | Route lạ trả về JSON thay vì trang 404 thân thiện | Điều hướng đến /nonexistent | Thêm custom 404 HTML page |

**Tổng lỗi**: [N] (Critical: [X] / Medium: [X] / Minor: [X] / UX: [X])

---

## ✅ Kết Luận

**Điểm mạnh**:
1. [Điểm mạnh 1]
2. [Điểm mạnh 2]

**Cần cải thiện (ưu tiên cao)**:
1. [Vấn đề] → [Cách sửa đề xuất]

**Cần cải thiện (ưu tiên thấp)**:
1. [Vấn đề] → [Cách sửa]

---

*Báo cáo được tạo bởi Antigravity AI Agent theo template `docs/test-report-template.md`*  
*Screenshots và recordings lưu tại: `[đường dẫn]`*
