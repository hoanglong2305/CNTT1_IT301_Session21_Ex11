# Phân tích và thiết kế: kỳ nghỉ k đêm rẻ nhất

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| window_totals | nightly: list[int], k: int | list[int] gồm $n - k + 1$ tổng giá kỳ nghỉ $k$ đêm | k <= 0: ValueError("số đêm phải lớn hơn 0"); k > n hoặc rỗng: []; k = 1: bằng nightly; k = n: 1 phần tử (tổng cả bảng) |
| cheapest_stay | nightly: list[int], k: int | tuple[int, int]: (ngày, tổng) rẻ nhất | k <= 0: ValueError; k > n hoặc rỗng: None; bằng giá: lấy ngày sớm nhất; k = 1 / k = n: ngày min / ngày 0 |
| stays_within | nightly: list[int], k: int, budget: int | list[int] ngày tăng dần có tổng <= budget | k <= 0: ValueError; k > n, rỗng hoặc không ngày nào thỏa: []; bằng giá: lấy hết |
| stay_report | nightly: list[int], k: int, budget: int | list[str] gồm 2 dòng báo cáo | k <= 0: ValueError; k > n hoặc rỗng: ["{k} đêm: bảng giá chỉ có {n} đêm"]; không ngày vừa ngân sách: dòng 2 ghi nhận ngày không có ngày nào |

*(Cả 4 hàm đều đạt Bẫy 5 — 365.000 đêm, k = 90.000 chạy trong $O(n)$, dưới 2 giây.)*

## 2. Quy trình bốn bước

1. **Tính lại từ đầu:** Với mỗi ngày d (0..n-k), tính lại sum(nightly[d:d + k]). Thời gian $O(n \cdot k)$.
2. **Phần lặp thừa:** Hai kỳ nghỉ kề nhau dùng chung $k - 1$ đêm (nightly[d + 1] đến nightly[d + k - 1]).
3. **Bỏ phần lặp (cửa sổ trượt):** Tính tổng cửa sổ đầu 1 lần; mỗi lần trượt cập nhật total = total + nightly[i] - nightly[i - k]. cheapest_stay và stays_within dùng lại window_totals; tự duyệt bằng < để giữ ngày sớm nhất khi bằng giá.
4. **Đối chiếu:** So khớp với cách tính lại trên 300 test ngẫu nhiên, kiểm tra 5 bẫy và đo thời gian với n = 365.000, k = 90.000.

## 3. Giải thuật window_totals và lưu đồ

- **B1:** Nếu k <= 0 → báo ValueError("số đêm phải lớn hơn 0").
- **B2:** Đặt n = len(nightly). Nếu k > n → trả [].
- **B3:** Tính total = sum(nightly[:k]), đặt totals = [total].
- **B4:** Với i từ k đến n - 1: cập nhật total = total + nightly[i] - nightly[i - k], thêm total vào totals.
- **B5:** Trả totals.

mermaid
flowchart TD
    B1["B1: k <= 0?"] -->|Đúng| ERR["ValueError"]
    B1 -->|Sai| B2["B2: k > n?"]
    B2 -->|Đúng| RET0["Trả []"]
    B2 -->|Sai| B3["B3: total = sum(nightly[:k]); totals = [total]"]
    B3 --> B4{"B4: i = k..n-1?"}
    B4 -->|Còn| UPD["total = total + nightly[i] - nightly[i-k]; totals.append(total)"]
    UPD --> B4
    B4 -->|Hết| B5["B5: Trả totals"]


## 4. Chạy tay k = 3

Bảng giá: NIGHTLY = [800, 800, 950, 1200, 1200, 800, 750, 750, 800, 950, 1300, 1300, 850, 700].
Khởi tạo (ngày 0): 800 + 800 + 950 = 2550.

| i | Thêm nightly[i] | Bớt nightly[i - 3] | Tổng mới | Ngày nhận phòng |
|---|---|---|---|---|
| 3 | 1200 | 800 | 2950 | 1 |
| 4 | 1200 | 800 | 3350 | 2 |
| 5 | 800 | 950 | 3200 | 3 |
| 6 | 750 | 1200 | 2750 | 4 |
| 7 | 750 | 1200 | 2300 | 5 |
| 8 | 800 | 800 | 2300 | 6 |

*(Các lần trượt i = 9..13 tiếp tục cho kết quả [2500, 3050, 3550, 3450, 2850]. Bằng giá 2300 ở ngày 5 và 6 → chọn ngày 5.)*

## 5. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| stay_report(NIGHTLY, 3, 2500) *(thường)* | ["3 đêm rẻ nhất: nhận ngày 5, tổng 2300", "Vừa ngân sách 2500: nhận ngày 5, 6, 7"] | Đúng như mong đợi |
| cheapest_stay([500, 300, 300, 500, 300, 300], 2) *(Bẫy 1)* | (1, 600) | (1, 600) |
| NIGHTLY, k=15, budget=9999 *(Bẫy 2)* | [], None, [], ["15 đêm: bảng giá chỉ có 14 đêm"] | [], None, [], ["15 đêm: bảng giá chỉ có 14 đêm"] |
| window_totals(NIGHTLY, 0) / cheapest_stay(NIGHTLY, -1) *(Bẫy 3)* | ValueError("số đêm phải lớn hơn 0") | ValueError("số đêm phải lớn hơn 0") |
| window_totals(NIGHTLY, 1) & cheapest_stay(NIGHTLY, 14) *(Bẫy 4)* | NIGHTLY & (0, 13150) | NIGHTLY & (0, 13150) |
| a dài 365.000, k = 90.000 *(Bẫy 5)* | Xong trong < 2 giây | (0, 94455000) trong 0.0453s |

## 6. Độ phức tạp, số phép cộng

Với $n = 365\,000$, $k = 90\,000$ (số cửa sổ $n - k + 1 = 275\,001$):

- **Tính lại:** $O(n \cdot k)$ thời gian, $O(n - k + 1)$ bộ nhớ.
  Số phép cộng: $(n - k + 1)(k - 1) = 275\,001 \times 89\,999 = 24\,749\,814\,999$.
- **Cửa sổ trượt:** $O(n)$ thời gian, $O(n - k + 1)$ bộ nhớ.
  Số phép cộng: $(k - 1) + (n - k) = 364\,999$ *(tính cả phép trừ: $2n - k - 1 = 639\,999$)*.
