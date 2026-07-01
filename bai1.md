# BÀI 1: PHÂN TÍCH & LỰA CHỌN PHƯƠNG ÁN TẠO MÃ NGUỒN

## 1. Đáp án được lựa chọn
* **Phương án được chọn:** **Phương án B**
  *(Dùng prompt: "Đóng vai Senior Java Developer. Nhiệm vụ: Viết class PaymentValidator kiểm tra tính hợp lệ của thẻ tín dụng. Ngữ cảnh: Hệ thống E-commerce, cần validate trước khi gửi API thanh toán. Ràng buộc: Dùng Java 17, triển khai thuật toán Luhn, ném ra ngoại lệ IllegalArgumentException nếu thẻ rỗng hoặc chứa chữ cái. Định dạng: Chỉ trả về mã nguồn Java trong một code block, không giải thích.")*

---

## 2. Phân tích lý do lựa chọn Phương án B (Tối ưu nhất)
Phương án B đạt hiệu quả tối ưu nhất nhờ việc áp dụng cấu trúc Prompt 5 thành phần chuẩn hóa. Dưới đây là phân tích chi tiết từng thành phần:

*   **Vai trò (Role) - "Đóng vai Senior Java Developer":**
    *   **Hiệu quả:** Định hình phong cách và tiêu chuẩn đầu ra cho AI. Khi đóng vai Senior Developer, AI sẽ viết code tuân thủ các nguyên tắc thiết kế tốt (như Clean Code, SOLID), sử dụng các API hiện đại và viết mã nguồn dễ bảo trì, tối ưu hiệu năng hơn là viết mã theo kiểu chắp vá.
*   **Mục tiêu (Objective) - "Nhiệm vụ: Viết class PaymentValidator kiểm tra tính hợp lệ của thẻ tín dụng":**
    *   **Hiệu quả:** Xác định rõ ràng công việc cần thực hiện. AI biết chính xác mình cần tạo ra một Class cụ thể với chức năng xác thực thẻ tín dụng, tránh việc sinh lan man sang các tính năng khác.
*   **Ngữ cảnh (Context) - "Hệ thống E-commerce, cần validate trước khi gửi API thanh toán":**
    *   **Hiệu quả:** Cung cấp thông tin nền tảng giúp AI hiểu vị trí của đoạn code trong kiến trúc hệ thống. Class này nằm ở biên trước khi gọi API bên thứ ba, do đó độ an toàn, độ tin cậy và việc kiểm soát dữ liệu đầu vào cực kỳ quan trọng.
*   **Ràng buộc (Constraints) - "Dùng Java 17, triển khai thuật toán Luhn, ném ra ngoại lệ IllegalArgumentException nếu thẻ rỗng hoặc chứa chữ cái":**
    *   **Hiệu quả:** Đây là phần quan trọng nhất để ngăn chặn lỗi logic. Ràng buộc này đảm bảo:
        *   Tương thích phiên bản ngôn ngữ (`Java 17`).
        *   Thuật toán chính xác (`Luhn algorithm`).
        *   Hành vi xử lý ngoại lệ đồng bộ với phần còn lại của dự án (`IllegalArgumentException` cho các trường hợp cụ thể: rỗng, chứa ký tự chữ cái).
*   **Định dạng (Format) - "Chỉ trả về mã nguồn Java trong một code block, không giải thích":**
    *   **Hiệu quả:** Loại bỏ hoàn toàn các phần văn bản giải thích rườm rà. Lập trình viên có thể sao chép trực tiếp code block vào IDE, tích hợp nhanh chóng vào quy trình CI/CD hoặc các công cụ tự động hóa mà không cần chỉnh sửa thủ công.

---

## 3. Phân tích lỗ hổng và rủi ro của các phương án bị loại trừ

### Phương án A:
*   **Lỗ hổng & Rủi ro:**
    *   **Thiếu ngữ cảnh & Ràng buộc:** Không chỉ định phiên bản Java (AI có thể dùng Java 8 hoặc các thư viện cũ đã bị loại bỏ bảo mật). Không chỉ định rõ cách xử lý lỗi (ví dụ: trả về `boolean` thay vì ném ngoại lệ, dẫn đến việc không khớp với thiết kế xử lý lỗi tập trung của dự án).
    *   **Rủi ro "ảo tưởng" (Hallucination) từ "ngắn gọn thôi nhé":** Việc ép AI viết code ngắn gọn có thể khiến nó tối giản các bước kiểm tra biên (Edge Cases), bỏ qua kiểm tra rỗng (`null` hoặc `empty`), bỏ qua kiểm tra ký tự đặc biệt, dẫn đến lỗ hổng bảo mật nghiêm trọng hoặc lỗi `NullPointerException` lúc runtime.
    *   **Định dạng đầu ra không kiểm soát:** AI sẽ sinh thêm rất nhiều đoạn văn giải thích thuật toán Luhn bằng ngôn ngữ tự nhiên trước và sau code block, gây mất thời gian cho lập trình viên khi copy code.

### Phương án C:
*   **Lỗ hổng & Rủi ro:**
    *   **Sai lệch ngữ cảnh và ôm đồm yêu cầu (Scope Creep):** Yêu cầu sinh thêm cả cơ sở dữ liệu SQL, hướng dẫn cài đặt DB và kết nối JDBC hoàn toàn lệch khỏi nhiệm vụ cốt lõi là viết class `PaymentValidator`.
    *   **Vi phạm các nguyên tắc thiết kế phần mềm (Design Anti-pattern):** AI sẽ có xu hướng viết một Class chứa cả logic xác thực, vừa kết nối JDBC để lưu thẻ. Điều này vi phạm nghiêm trọng nguyên lý đơn nhiệm (Single Responsibility Principle - SRP), tạo ra nợ kỹ thuật lớn và rủi ro rò rỉ dữ liệu nhạy cảm (số thẻ tín dụng lưu thẳng vào DB thông qua JDBC thô).
    *   **Chất lượng code kém:** Khi tập trung vào quá nhiều nhiệm vụ (SQL, cài đặt, JDBC), AI sẽ không thể tối ưu hóa thuật toán Luhn hoặc các trường hợp ngoại lệ cho hàm `PaymentValidator`. Code sinh ra sẽ mang tính chất chắp vá, không thể đưa vào môi trường Production.
