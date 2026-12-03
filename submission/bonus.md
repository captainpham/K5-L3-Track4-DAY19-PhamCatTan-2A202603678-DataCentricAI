# Bonus · Đêm giả có thay được đêm thật không?

C = D19-v1 + 60 khung `lam_toi` sinh từ các khung train ban ngày (nguồn `aug`, có khung cha, không tốn suất gán nhãn).
A, B, C dùng cùng giao thức đã khóa (15 epoch, `imgsz=640`, seed 0) và cùng test niêm phong (234 khung, 24 phiên).
Lát tối của test gồm 42 khung, 847 người, 10 phiên có người.

| Mô hình | mAP50 toàn test | mAP50 tối | recall tối | recall người tối |
|---|---:|---:|---:|---:|
| A · D19-v1 | 0.291 | 0.281 | 0.331 | 0.288 |
| B · D19-v2 (+60 khung pool thật) | 0.299 | 0.298 | 0.343 | 0.270 |
| C · v1 + 60 khung đêm giả | 0.294 | 0.276 | 0.335 | 0.285 |

**Kết quả.** C gần như trùng với A trên lát tối: mAP50 tối giảm 0.005, recall tối tăng 0.004, recall người tối giảm 0.003.
Với cùng 60 khung thêm vào, B (ảnh tối thật từ pool) cải thiện mAP50 tối nhiều hơn C (0.298 so với 0.276) và recall tối
cao hơn (0.343 so với 0.335). Trên recall người tối thì không mô hình nào vượt A. Khoảng tin cậy 95 % bootstrap theo phiên
của A (0.16–0.40) và B (0.15–0.36) chồng gần như hoàn toàn, nên mọi chênh lệch ở chỉ số này đều nằm trong nhiễu do chỉ có 10 phiên tối.

**Vì sao đêm giả không thay được đêm thật.** `lam_toi` giảm sáng đều toàn khung bằng một hàm gamma, thêm ám xanh và nhiễu Gauss.
Ảnh đêm thật trong test (ví dụ T0012, T0018) lại có đèn đường và đèn xe gây chói, vùng đen đặc, ám cam của đèn natri, và người
chỉ nhìn rõ khi đứng gần nguồn sáng. Ngoài ra, khung đêm giả vẫn là cùng cảnh, cùng phiên với khung cha ban ngày, nên không
thêm lần quay độc lập nào. Mô hình chỉ học được "ảnh ngày bị tối đi", không học được phân bố của ban đêm thật.

**Kết luận.** Ở lần chạy này, đêm giả miễn phí nhưng không cải thiện lát tối so với A. Khung tối thật từ phiên mới (B) cải
thiện mAP50 tối rõ hơn nhưng vẫn chưa đạt ngưỡng recall người đã khóa. Đêm giả có thể dùng bổ trợ, nhưng không thay được
việc thu thập và gán nhãn các phiên đêm thật. Muốn kết luận chắc hơn cần thêm phiên tối trong test và lặp lại 2–3 seed.
