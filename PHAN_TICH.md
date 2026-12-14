# Phân tích và thiết kế: phát hiện danh sách phát bị lặp vòng

## 1. Input / Output

| Hàm | Đầu vào | Trả về bình thường | Trả về trong các bẫy |
|---|---|---|---|
| has_loop_v1(head) | head (Node hoặc None) | False nếu duyệt tới None | Bẫy 1 (cuối trỏ đầu): True. Bẫy 2 (node tự trỏ chính nó): True. Bẫy 3 (None hoặc 1 node): False. Bẫy 4 (trùng mã nhưng không lặp node): False. |
| has_loop_v2(head) | head (Node hoặc None) | False nếu duyệt tới None | Bẫy 1: True. Bẫy 2: True. Bẫy 3: False. Bẫy 4: False. |
| count_message(head) | head (Node hoặc None) | "Danh sách phát có X bài." | Bẫy 3 (head là None): "Danh sách phát đang trống." Bẫy 4 (trùng mã không lặp): "Danh sách phát có 4 bài." Bẫy 5 (lặp vòng): "Danh sách phát bị lặp vòng, không thể đếm." |

## 2. Đề xuất các giải pháp

### Giải pháp 1: Lưu tập các node đã đi qua (has_loop_v1)
Duyệt danh sách từ head, dùng một tập hợp (set) để ghi nhớ các đối tượng node đã đi qua. Nếu gặp lại một node đã nằm trong set thì kết luận có lặp vòng (trả về True); nếu đi tới None thì không lặp vòng (trả về False).

Minh họa trên ZM001 -> ZM002 -> ZM003 -> ZM004 -> ZM005 -> ZM003:

    Đi qua ZM001 -> visited = {ZM001}
    Đi qua ZM002 -> visited = {ZM001, ZM002}
    Đi qua ZM003 -> visited = {ZM001, ZM002, ZM003}
    Đi qua ZM004 -> visited = {ZM001, ZM002, ZM003, ZM004}
    Đi qua ZM005 -> visited = {ZM001, ZM002, ZM003, ZM004, ZM005}
    Tiếp theo là ZM003 (đã có trong visited) -> trả về True

Mã giả:

    HÀM has_loop_v1(head):
        visited <- tập rỗng
        curr <- head
        TRONG KHI curr != None:
            NẾU curr nằm trong visited:
                TRẢ VỀ True
            thêm curr vào visited
            curr <- curr.next
        TRẢ VỀ False

### Giải pháp 2: Hai con trỏ nhanh và chậm - Floyd (has_loop_v2)
Dùng hai con trỏ slow và fast cùng xuất phát từ head. Mỗi bước, slow đi 1 node còn fast đi 2 node; nếu không có vòng thì fast sẽ chạm None, còn nếu có vòng thì fast sẽ bắt kịp và gặp lại slow (slow is fast).

Minh họa trên ZM001 -> ZM002 -> ZM003 -> ZM004 -> ZM005 -> ZM003:

    Khởi tạo: slow = ZM001, fast = ZM001
    Bước 1:   slow = ZM002, fast = ZM003
    Bước 2:   slow = ZM003, fast = ZM005
    Bước 3:   slow = ZM004, fast = ZM004  (slow is fast -> trả về True)

Mã giả:

    HÀM has_loop_v2(head):
        slow <- head
        fast <- head
        TRONG KHI fast != None VÀ fast.next != None:
            slow <- slow.next
            fast <- fast.next.next
            NẾU slow == fast:
                TRẢ VỀ True
        TRẢ VỀ False

## 3. So sánh các giải pháp

| Tiêu chí | Giải pháp 1 (Set node đã thăm) | Giải pháp 2 (Hai con trỏ Floyd) |
|---|---|---|
| Thời gian (Big-O) | O(n) | O(n) |
| Bộ nhớ dùng thêm (Big-O) | O(n) | O(1) |
| Có luôn dừng hay không và vì sao | Luôn dừng: hoặc gặp None sau n bước, hoặc gặp lại node cũ khi đi hết vòng. | Luôn dừng: nếu không vòng, fast tới None; nếu có vòng có độ dài L, mỗi bước khoảng cách giữa fast và slow giảm 1 nên chắc chắn gặp nhau. |
| Độ dễ đọc và bảo trì | Rất trực quan, dễ hiểu | Ngắn gọn, nhưng cần hiểu tính chất đuổi kịp trong vòng |
| Mức phù hợp với bối cảnh | Tốn thêm RAM trên điện thoại khi danh sách lớn | Rất phù hợp chạy trên điện thoại với 10.000 bài |

## 4. Lựa chọn và ước lượng bộ nhớ

- Chọn Giải pháp 2 (has_loop_v2) cho count_message vì có thời gian O(n) nhưng bộ nhớ dùng thêm chỉ O(1), không tốn RAM khi mở danh sách dài tới 10.000 bài trên điện thoại.
- Ước lượng bộ nhớ dùng thêm với danh sách 10.000 bài không lặp vòng:
  - Giải pháp 1: phải ghi nhớ 10.000 node trong set.
  - Giải pháp 2: chỉ ghi nhớ 2 con trỏ (slow và fast).

## 5. Bảng chạy tay

### Giải pháp 1 (has_loop_v1)

Danh sách bình thường (ZM001 -> ZM002 -> ZM003 -> ZM004 -> ZM005 -> None):

| Bước | curr | visited sau bước | Kết quả |
|---|---|---|---|
| 1 | ZM001 | {ZM001} | Tiếp tục |
| 2 | ZM002 | {ZM001, ZM002} | Tiếp tục |
| 3 | ZM003 | {ZM001, ZM002, ZM003} | Tiếp tục |
| 4 | ZM004 | {ZM001, ZM002, ZM003, ZM004} | Tiếp tục |
| 5 | ZM005 | {ZM001, ZM002, ZM003, ZM004, ZM005} | Tiếp tục |
| 6 | None | {ZM001, ZM002, ZM003, ZM004, ZM005} | Trả về False |

Danh sách lặp vòng về ZM003 (ZM001 -> ZM002 -> ZM003 -> ZM004 -> ZM005 -> ZM003):

| Bước | curr | visited sau bước | Kết quả |
|---|---|---|---|
| 1 | ZM001 | {ZM001} | Tiếp tục |
| 2 | ZM002 | {ZM001, ZM002} | Tiếp tục |
| 3 | ZM003 | {ZM001, ZM002, ZM003} | Tiếp tục |
| 4 | ZM004 | {ZM001, ZM002, ZM003, ZM004} | Tiếp tục |
| 5 | ZM005 | {ZM001, ZM002, ZM003, ZM004, ZM005} | Tiếp tục |
| 6 | ZM003 | Đã có trong visited | Trả về True |

### Giải pháp 2 (has_loop_v2)

Danh sách bình thường (ZM001 -> ZM002 -> ZM003 -> ZM004 -> ZM005 -> None):

| Bước | slow | fast | Kết quả |
|---|---|---|---|
| Khởi tạo | ZM001 | ZM001 | Bắt đầu |
| 1 | ZM002 | ZM003 | Tiếp tục |
| 2 | ZM003 | ZM005 | fast.next là None -> dừng vòng lặp, trả về False |

Danh sách lặp vòng về ZM003 (ZM001 -> ZM002 -> ZM003 -> ZM004 -> ZM005 -> ZM003):

| Bước | slow | fast | Kết quả |
|---|---|---|---|
| Khởi tạo | ZM001 | ZM001 | Bắt đầu |
| 1 | ZM002 | ZM003 | Tiếp tục |
| 2 | ZM003 | ZM005 | Tiếp tục |
| 3 | ZM004 | ZM004 | slow is fast -> trả về True |
