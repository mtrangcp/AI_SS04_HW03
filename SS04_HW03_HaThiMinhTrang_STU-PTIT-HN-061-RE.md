## 1. Phân tích lý do Prompt thô dễ bỏ sót lỗi logic biên

Khi sử dụng một prompt chung chung như _"Mã này bị lỗi gì?"_, AI rất dễ bỏ qua lỗi logic ngầm này vì những lý do sau:

- **Không vi phạm cú pháp (Syntactically Correct):** Đoạn mã nguồn hoàn toàn hợp lệ về mặt cú pháp của ngôn ngữ Java. Không có lỗi biên dịch (Compile Error), không có biến chưa khai báo, và cấu trúc vòng lặp lồng nhau hoàn toàn đúng quy định ngữ pháp.
- **Thiếu dữ liệu kiểm thử (Test Cases) định hướng:** AI hoạt động dựa trên xác suất và nhận diện mẫu. Nếu không bị ép buộc chạy thử nhẩm (dry-run) với một bộ dữ liệu kiểm thử biên cụ thể, AI có xu hướng "đọc lướt" qua logic và mặc định hiểu rằng thuật toán tìm trùng lặp hai vòng lặp lồng nhau truyền thống đang hoạt động đúng.
- **"Bẫy" logic tự so sánh:** Biểu thức `for (int j = i; ...)` nhìn qua rất giống với thuật toán tối ưu mảng dịch chuyển thông thường `for (int j = i + 1; ...)`. Sự thiếu sót dấu `+ 1` là một lỗi logic biên rất nhỏ về mặt ký tự nhưng thay đổi hoàn toàn bản chất vận hành, khiến AI dễ dàng bỏ qua nếu chỉ phân tích tổng quan bề nổi của mã nguồn.

## 2. Nội dung Prompt tối ưu mới thiết kế (Áp dụng cấu trúc chuyên sâu)

````text
Vai trò: Hãy đóng vai trò là một Chuyên gia Kiểm toán Mã nguồn (Code Auditor) chuyên nghiệp.

Ngữ cảnh & Vấn đề: Tôi có một hàm Java được thiết kế với mục đích tìm phần tử trùng lặp đầu tiên xuất hiện trong một mảng số nguyên. Tuy nhiên, hàm này đang gặp một lỗi logic nghiêm trọng khiến nó hoạt động sai hoàn toàn.

Dưới đây là mã nguồn lỗi:
```java
public class DuplicateFinder {
    public static Integer findDuplicate(int[] arr) {
        for (int i = 0; i < arr.length; i++) {
            for (int j = i; j < arr.length; j++) {
                if (arr[i] == arr[j]) {
                    return arr[i];
                }
            }
        }
        return null;
    }
}

````

Ca kiểm thử lỗi thực tế (Failed Test Case):
Khi tôi truyền vào mảng `int[] arr = {1, 2, 3, 4};` (đây là mảng gồm các phần tử phân biệt, hoàn toàn không có phần tử trùng lặp), hàm chạy và lập tức trả về kết quả là `1` thay vì phải trả về `null`.

Mục tiêu & Ràng buộc:

1. Hãy đóng vai trò Code Auditor phân tích từng bước thực thi của vòng lặp (dry-run) với ca kiểm thử trên để chỉ ra nguyên nhân gốc rễ tại sao `arr[i] == arr[j]` luôn luôn đúng ngay từ vòng lặp đầu tiên.
2. Hãy tái cấu trúc lại hoàn toàn hàm này. Thay vì sửa lỗi ở 2 vòng lặp lồng nhau (độ phức tạp O(N^2)), hãy nâng cấp giải toán bằng cách sử dụng cấu trúc dữ liệu `HashSet` để tối ưu hiệu năng thời gian xuống mức O(N).
3. Đảm bảo giữ nguyên kiểu dữ liệu đầu vào `int[]` và kiểu trả về `Integer`.

Định dạng đầu ra: Câu trả lời bằng tiếng Việt, phân tích rõ ràng lỗi lặp biên và cung cấp khối mã nguồn Java hoàn chỉnh, tối ưu sau khi sửa lỗi.

````

---

## 3. Đoạn mô phỏng phản hồi của AI (Bao gồm giải thích và mã nguồn tối ưu)

> **[MINH CHỨNG CHẠY THỬ NGHIỆM VỚI AI]**

### Phân tích từ Code Auditor:

**Nguyên nhân gốc rễ (Root Cause):**
Lỗi nằm ở biểu thức khởi tạo của vòng lặp bên trong: `int j = i`.
Khi chương trình bắt đầu chạy ở lượt đầu tiên (`i = 0`), vòng lặp bên trong cũng khởi tạo `j = 0`. Lúc này, câu lệnh điều kiện sẽ so sánh `if (arr[0] == arr[0])`. Vì một phần tử luôn luôn bằng chính nó, biểu thức này ngay lập tức trả về giá trị `true`. Kết quả là hàm dừng lại và `return arr[0]` (tức là số `1` trong mảng `{1, 2, 3, 4}`) ngay lập tức, bất kể các phần tử phía sau có trùng nhau hay không.

### Mã nguồn Java hoàn chỉnh đã tối ưu với `HashSet` ($O(N)$):

Sử dụng `HashSet` giúp chúng ta chỉ cần duyệt mảng duy nhất một lần. Cấu trúc dữ liệu này cho phép kiểm tra sự tồn tại và thêm phần tử mới với độ phức tạp thời gian trung bình là $O(1)$, từ đó giảm tổng độ phức tạp thuật toán từ $O(N^2)$ xuống $O(N)$.

```java
import java.util.HashSet;
import java.util.Set;

/**
 * Lớp DuplicateFinder đã được sửa đổi và tối ưu thuật toán.
 * Độ phức tạp thời gian: O(N)
 * Độ phức tạp không gian: O(N)
 */
public class DuplicateFinder {

    /**
     * Tìm phần tử trùng lặp đầu tiên xuất hiện trong mảng.
     * * @param arr Mảng số nguyên đầu vào
     * @return Phần tử trùng lặp đầu tiên tìm thấy, hoặc null nếu không có phần tử trùng.
     */
    public static Integer findDuplicate(int[] arr) {
        // Kiểm tra điều kiện biên nếu mảng null hoặc rỗng
        if (arr == null || arr.length == 0) {
            return null;
        }

        // Sử dụng HashSet để lưu trữ các phần tử đã duyệt qua
        Set<Integer> seenNumbers = new HashSet<>();

        for (int number : arr) {
            // Nếu phần tử đã tồn tại trong Set, nghĩa là ta đã tìm thấy phần tử trùng lặp đầu tiên
            if (seenNumbers.contains(number)) {
                return number;
            }
            // Nếu chưa có, thêm phần tử đó vào Set để đánh dấu
            seenNumbers.add(number);
        }

        // Trả về null nếu đã duyệt hết mảng mà không phát hiện phần tử trùng lặp nào
        return null;
    }
}

````
