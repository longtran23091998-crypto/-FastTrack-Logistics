# Test Report - FASTTRACK SHIPPING CALCULATOR

## Mục tiêu
Kiểm thử hàm `calculateShippingFee(serviceType, weight)` để đảm bảo:
- Tính đúng cước vận chuyển.
- Xử lý đúng các loại dịch vụ.
- Xử lý đúng các mức khối lượng.
- Chặn được dữ liệu đầu vào không hợp lệ.

---

## Test Cases

| Test Case | Input | Expected Output | Actual Output | Status |
|-----------|-------|-----------------|---------------|--------|
| TC01 | ("STANDARD", 3) | 20000 | 20000 | ✅ PASS |
| TC02 | ("STANDARD", 10) | 30000 | 30000 | ✅ PASS |
| TC03 | ("EXPRESS", 15) | 50000 | 50000 | ✅ PASS |
| TC04 | ("SAME_DAY", 25) | 130000 | 130000 | ✅ PASS |
| TC05 | ("STANDARD", 0) | 20000 | 20000 | ✅ PASS |
| TC06 | ("EXPRESS", 20) | 50000 | 50000 | ✅ PASS |
| TC07 | ("VIP", 10) | Lỗi: Loại dịch vụ không hợp lệ! | Lỗi: Loại dịch vụ không hợp lệ! | ✅ PASS |
| TC08 | ("", 10) | Lỗi: Loại dịch vụ không hợp lệ! | Lỗi: Loại dịch vụ không hợp lệ! | ✅ PASS |
| TC09 | ("STANDARD", -5) | Lỗi: Khối lượng không hợp lệ! | Lỗi: Khối lượng không hợp lệ! | ✅ PASS |

---

## Kết luận

- Tổng số Test Case: **9**
- PASS: **9**
- FAIL: **0**

### Đánh giá

Hàm `calculateShippingFee()` đã hoạt động đúng theo yêu cầu:

- Xử lý chính xác 3 loại dịch vụ (`STANDARD`, `EXPRESS`, `SAME_DAY`) bằng `switch-case`.
- Tính đúng phụ phí theo khối lượng bằng `if...else if...else`.
- Xử lý đầy đủ các trường hợp biên (0kg, 20kg, >20kg).
- Phát hiện và thông báo lỗi khi:
  - Loại dịch vụ không hợp lệ.
  - Chuỗi dịch vụ rỗng.
  - Khối lượng âm.

**Kết quả cuối cùng:** ✅ Toàn bộ test case đều **PASS**, chương trình đáp ứng đầy đủ yêu cầu của bài toán.