1. Ý đồ thiết kế quy trình 2 bước

Bước 1 (Sinh mã nguồn): Tập trung vào việc hiện thực hóa chính xác 100% nghiệp vụ và xử lý triệt để các trường hợp dữ liệu biên (null, rỗng). Chấp nhận để AI viết giải pháp trực quan (thường là $O(N^2)$) nhằm kiểm chứng logic đúng trước.

Bước 2 (Kiểm chứng & Tối ưu): Đóng vai trò kiểm toán (Audit), ép hiệu năng hệ thống từ $O(N^2)$ xuống $O(N \log N)$ để đáp ứng tải 10,000 giao dịch bằng cách định hướng thuật toán chia để trị (gom nhóm + sắp xếp tuyến tính).

2. Thiết kế các Prompt
Bước 1: Prompt sinh mã nguồn (Code Generation Prompt)
Vai trò: Hãy đóng vai trò là một Java Senior Developer của dự án FinTech "SmartCheck".

Ngữ cảnh & Nghiệp vụ: Tôi cần bạn viết một lớp FraudDetector có phương thức public List<Transaction> detectFraud(List<Transaction> transactions) trả về danh sách các giao dịch đáng ngờ dựa trên 2 quy tắc:

Giao dịch có số tiền > 100,000,000 VND bị gắn cờ ngay lập tức.

Hai giao dịch liên tiếp của cùng một cardId tại hai vị trí (location) khác nhau trong thời gian < 10 phút thì cả 2 đều bị gắn cờ.

Ràng buộc kỹ thuật:

Sử dụng Java 8 LocalDateTime và Duration để tính chênh lệch thời gian.

Xử lý an toàn các trường hợp biên: danh sách đầu vào null, rỗng, hoặc giao dịch bị khuyết thiếu cardId, location, timestamp.

Định nghĩa cấu trúc class Transaction đơn giản gồm: id, cardId, amount, location, timestamp.

Bước 2: Prompt kiểm chứng chéo hiệu năng (Performance Audit Prompt)
Vai trò: Hãy đóng vai trò là một Chuyên gia tối ưu thuật toán (Performance Tuning Expert).

Ngữ cảnh: Đoạn code ở Bước 1 đang sử dụng hai vòng lặp lồng nhau khiến độ phức tạp thời gian là $O(N^2)$. Khi danh sách giao dịch tăng lên tới 10,000 phần tử, hệ thống SmartCheck bị nghẽn và phản hồi rất chậm.

Mục tiêu & Ràng buộc: > 
1. Hãy phân tích điểm nghẽn hiệu năng của mã nguồn cũ.
2. Tối ưu lại phương thức detectFraud bằng cách gom nhóm giao dịch theo cardId (sử dụng Map), sau đó sắp xếp theo timestamp tăng dần để chỉ cần so sánh các giao dịch lân cận. Mục tiêu là đưa độ phức tạp thời gian tổng thể về mức $O(N \log N)$.

Định dạng: Phân tích ngắn gọn điểm nghẽn và cung cấp mã nguồn Java sau tối ưu.

3. Minh chứng thực tế (Log chat 2 lượt)

[LƯỢT CHAT 1] - Sinh mã nguồn ban đầu
import java.time.Duration;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.HashSet;
import java.util.List;
import java.util.Set;

class Transaction {
    String id;
    String cardId;
    double amount;
    String location;
    LocalDateTime timestamp;
    // Constructor, getters, setters bỏ qua để ngắn gọn
}

public class FraudDetector {
    public List<Transaction> detectFraud(List<Transaction> transactions) {
        Set<Transaction> fraudSet = new HashSet<>();
        if (transactions == null || transactions.isEmpty()) return new ArrayList<>();

        int n = transactions.size();
        for (int i = 0; i < n; i++) {
            Transaction t1 = transactions.get(i);
            if (t1 == null || t1.cardId == null || t1.location == null || t1.timestamp == null) continue;

            // Quy tắc 1: Lớn hơn 100tr
            if (t1.amount > 100000000) {
                fraudSet.add(t1);
            }

            // Quy tắc 2: Duyệt lồng O(N^2) để tìm giao dịch bất thường vị trí
            for (int j = i + 1; j < n; j++) {
                Transaction t2 = transactions.get(j);
                if (t2 == null || t2.cardId == null || t2.location == null || t2.timestamp == null) continue;

                if (t1.cardId.equals(t2.cardId) && !t1.location.equalsIgnoreCase(t2.location)) {
                    long minutes = Math.abs(Duration.between(t1.timestamp, t2.timestamp).toMinutes());
                    if (minutes < 10) {
                        fraudSet.add(t1);
                        fraudSet.add(t2);
                    }
                }
            }
        }
        return new ArrayList<>(fraudSet);
    }
}

[LƯỢT CHAT 2] - Kiểm chứng và Tối ưu hiệu năng
Phân tích điểm nghẽn (Bottleneck Audit)Mã nguồn ở Bước 1 duyệt qua mọi cặp giao dịch bằng 2 vòng lặp lồng nhau. Với $N = 10,000$, số lượt so sánh là 
N(N-1)/2 sấp sỉ 50,000,000 phép tính, gây quá tải CPU.

Giải pháp tối ưu (O(N log N))Gom nhóm giao dịch theo cardId vào HashMap mất O(N). Sắp xếp danh sách giao dịch của từng thẻ mất O(N log N). Sau khi sắp xếp, ta chỉ cần so sánh các phần tử liên tiếp (lân cận) mất O(N). Tổng độ phức tạp giảm xuống O(N log N), xử lý 10,000 phần tử chỉ trong vài mili-giây.

import java.time.Duration;
import java.util.*;

public class FraudDetector {
    public List<Transaction> detectFraud(List<Transaction> transactions) {
        Set<Transaction> fraudSet = new HashSet<>();
        if (transactions == null || transactions.isEmpty()) return new ArrayList<>();

        // Map nhóm các giao dịch hợp lệ theo cardId
        Map<String, List<Transaction>> map = new HashMap<>();

        for (Transaction t : transactions) {
            if (t == null || t.cardId == null || t.location == null || t.timestamp == null) continue;

            // Kiểm tra quy tắc 1 ngay khi duyệt
            if (t.amount > 100000000) {
                fraudSet.add(t);
            }
            map.computeIfAbsent(t.cardId, k -> new ArrayList<>()).add(t);
        }

        // Kiểm tra quy tắc 2: Xử lý cục bộ trên từng cardId
        for (List<Transaction> cardTxns : map.values()) {
            if (cardTxns.size() < 2) continue;

            // Sắp xếp theo thời gian tăng dần O(N log N)
            cardTxns.sort(Comparator.comparing(t -> t.timestamp));

            // Chỉ so sánh các phần tử lân cận nhau O(N)
            for (int i = 0; i < cardTxns.size() - 1; i++) {
                Transaction current = cardTxns.get(i);
                Transaction next = cardTxns.get(i + 1);

                if (!current.location.equalsIgnoreCase(next.location)) {
                    long minutes = Duration.between(current.timestamp, next.timestamp).toMinutes();
                    if (minutes < 10) {
                        fraudSet.add(current);
                        fraudSet.add(next);
                    }
                }
            }
        }
        return new ArrayList<>(fraudSet);
    }
}