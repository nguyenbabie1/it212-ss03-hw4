# **Đáp án: C**

Phương án **C** là đáp án đúng vì phản ánh chính xác quy trình **Iterative Prompting (Prompt lặp và tối ưu)** đã học trong Lesson 4\.

## **Vì sao phương án C đúng?**

Iterative Prompting là quá trình làm việc với AI theo nhiều vòng lặp để từng bước cải thiện kết quả.

Quy trình chuẩn gồm:

### **Bước 1: Đánh giá kết quả (Evaluate)**

AI ban đầu sinh ra thuật toán:

for(int i \= 2; i \< n; i++)

Thuật toán này:

* Hoạt động đúng về mặt logic.  
* Nhưng hiệu năng kém.  
* Độ phức tạp thời gian là O(n).

Người dùng cần nhận ra kết quả chưa đạt yêu cầu tối ưu.

### **Bước 2: Nhận diện vấn đề (Identify Issues)**

Người dùng chỉ rõ:

* Vòng lặp chạy đến `n - 1`.  
* Không phù hợp với số lớn.  
* Chưa tận dụng tính chất toán học của số nguyên tố.

Ví dụ:

Code chạy đúng nhưng chưa tối ưu.

Vòng lặp hiện đang duyệt từ 2 đến n-1 nên độ phức tạp là O(n).

### **Bước 3: Tinh chỉnh Prompt (Refine Prompt)**

Người dùng tiếp tục hướng dẫn AI:

Hãy sửa thuật toán để chỉ duyệt từ 2 đến căn bậc hai của n.

Sử dụng Math.sqrt(n).

Mục tiêu là giảm độ phức tạp từ O(n) xuống O(sqrt(n)).

AI lúc này có thêm thông tin cụ thể để cải thiện kết quả.

Ví dụ thuật toán tối ưu:

for (int i \= 2; i \<= Math.sqrt(n); i++) {

    if (n % i \== 0\) {

        return false;

    }

}

Độ phức tạp giảm từ:

O(n)

xuống:

O(√n)

Đây chính là bản chất của Iterative Prompting:

Đánh giá → Nhận diện lỗi → Cung cấp phản hồi cụ thể → Nhận kết quả tốt hơn.

# **Vì sao phương án A sai?**

### **Phương án A**

Bỏ cuộc và tự viết lại code.

Nhược điểm:

* Không tận dụng được khả năng cải thiện của AI.  
* Mất lợi ích của quy trình cộng tác giữa người và AI.  
* Không phải Iterative Prompting vì không có bước phản hồi và tinh chỉnh.

Hệ quả:

* Tốn thời gian hơn.  
* Không học được cách hướng dẫn AI tạo kết quả tốt hơn ở các lần sau.

# **Vì sao phương án B sai?**

### **Phương án B**

Mở chat mới và gửi lại prompt cũ.

Nhược điểm:

* AI không biết kết quả trước đó có vấn đề gì.  
* Không cung cấp phản hồi cụ thể.  
* Đổi chữ hoa chữ thường gần như không làm thay đổi yêu cầu.

Hệ quả:

AI rất có thể lại trả về:

for(int i \= 2; i \< n; i++)

hoặc một phiên bản tương tự.

Đây là hành động "thử vận may" chứ không phải tối ưu prompt.

# **Kết luận**

* **Đáp án đúng: C**

Vì phương án C thực hiện đầy đủ quy trình Iterative Prompting:

* Đánh giá kết quả ban đầu.  
* Xác định điểm chưa tối ưu.  
* Đưa phản hồi cụ thể.  
* Bổ sung yêu cầu kỹ thuật rõ ràng.  
* Yêu cầu AI cải thiện thuật toán từ O(n) xuống O(√n).

Đây là cách sử dụng AI hiệu quả nhất trong thực tế khi kết quả ở lần đầu chưa đáp ứng đúng yêu cầu.

