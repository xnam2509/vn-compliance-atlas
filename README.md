# VN Compliance Atlas

Tra cứu văn bản pháp lý về an ninh mạng, dữ liệu cá nhân và trí tuệ nhân tạo của Việt Nam, Lào, Campuchia, Philippines, đối chiếu với các khung kiểm soát quốc tế và danh mục giải pháp an ninh mạng.

**Mở portal:** https://xnam2509.github.io/vn-compliance-atlas/

Cập nhật dữ liệu: 25/12/2026

---

## Nội dung

| Hạng mục | Số lượng |
|---|---|
| Văn bản pháp lý | 137 (Việt Nam 54, Lào 31, Campuchia 13, Philippines 31, Quốc tế 8) |
| Mức ảnh hưởng | Cao 51, Trung bình 60, Thấp 26 |
| Văn bản có ánh xạ nghĩa vụ | 107 |
| Sản phẩm, giải pháp | 1.682 |
| Loại giải pháp | 97 (ánh xạ 104 loại) |
| Hãng | 228 |
| Nhà phân phối | 16 |

Khung đối chiếu:

- NIST Cybersecurity Framework 2.0 (áp dụng cho mọi nước)
- ISO/IEC 27001:2022 Phụ lục A (93 biện pháp)
- NIST SP 800-53 Rev. 5, theo nhóm kiểm soát (20 nhóm)
- CIS Controls v8.1.2 (18 nhóm)
- TCVN 14423:2026 (133 mục, chỉ áp cho văn bản Việt Nam)
- Chỉ số bảo đảm an ninh mạng theo Quyết định 1964/QĐ-TTg (29 tiêu chí, chỉ áp cho văn bản Việt Nam)

## Các màn hình

| Tab | Dùng để |
|---|---|
| Tổng quan | Số liệu chung, văn bản theo nhóm và nước, sản phẩm theo chức năng NIST CSF |
| Văn bản pháp lý | Lọc theo nước, nhóm, mức ảnh hưởng, tình trạng hiệu lực; xem tóm tắt, nghĩa vụ chính, điều khoản, đối tượng, thời hạn, ánh xạ khung kiểm soát, loại giải pháp liên quan, nút mở nguồn chính thức |
| Giải pháp | Lọc theo danh mục giải pháp và theo **Khu vực đối chiếu** (chọn nhiều): Quốc tế (NIST CSF, ISO 27001, SP 800-53, CIS), Việt Nam (TCVN 14423 theo cấp độ, Chỉ số 1964, văn bản pháp lý), Lào, Campuchia, Philippines (văn bản pháp lý) |
| Hãng | Quốc gia trụ sở, lĩnh vực, website, kênh bán, nhà phân phối, sản phẩm |
| Nhà phân phối | Thị trường, trụ sở, website, các hãng phân phối |
| Khung đối chiếu | Danh mục TCVN 14423, Chỉ số 1964, ISO 27001, SP 800-53, CIS và số sản phẩm liên quan |

Có ô tìm kiếm chung (số hiệu, tên văn bản, sản phẩm, hãng), giao diện tiếng Việt và tiếng Anh, chế độ sáng và tối, dùng được trên điện thoại.

## Cách dùng nhanh

1. Tìm một văn bản: gõ số hiệu (ví dụ `116/2025`) vào ô tìm kiếm, chọn văn bản, xem nghĩa vụ và giải pháp liên quan.
2. Tìm giải pháp đáp ứng một yêu cầu: tab Giải pháp, chọn Khu vực đối chiếu (ví dụ Việt Nam), chọn cấp độ TCVN 14423 hoặc văn bản pháp lý.
3. Tìm nơi mua: mở trang sản phẩm để xem hãng, nhà phân phối hoặc kênh bán (hãng bán trực tiếp, hoặc qua đối tác không qua nhà phân phối), nút mở trang sản phẩm của hãng.

## Nguồn dữ liệu và phương pháp

- **Văn bản pháp lý:** văn bản gốc từ Công báo, cổng thông tin Chính phủ và cơ quan ban hành của từng nước; khi chưa có nguồn chính thức công khai, dùng bản đăng của bên thứ ba (nút nguồn ghi rõ "bên thứ ba"); bản tiếng Anh là bản dịch tham khảo khi không có bản chính thức. Ghi rõ tình trạng hiệu lực và điểm chưa xác minh.
- **Ánh xạ nghĩa vụ:** loại giải pháp chỉ được gắn vào nghĩa vụ khi câu chữ nghĩa vụ nêu chức năng đó; mỗi ánh xạ có mức tin cậy (Cao, Trung bình, Thấp).
- **Sản phẩm, hãng:** thông tin từ trang chính thức của hãng; nhà phân phối theo thông tin công bố của hãng hoặc nhà phân phối.
- Không đưa họ tên, số điện thoại, email cá nhân của đầu mối nhà phân phối.

## Giới hạn trách nhiệm

- Nội dung là **tài liệu tham khảo**, tổng hợp phục vụ nghiên cứu cá nhân, không phải ý kiến pháp lý. Cần tư vấn pháp lý trước khi áp dụng.
- Ánh xạ giữa văn bản, khung kiểm soát và giải pháp là cách hiểu của người tổng hợp; có thể có cách hiểu khác.
- Văn bản có thể đã được sửa đổi sau ngày cập nhật. Kiểm tra văn bản gốc trước khi sử dụng.
- Tên hãng, sản phẩm thuộc chủ sở hữu tương ứng; việc liệt kê không phải khuyến nghị mua hàng.

## Cấu trúc repository

| Tệp | Nội dung |
|---|---|
| `index.html` | Toàn bộ portal trong một tệp (giao diện và dữ liệu), chạy trực tiếp trên GitHub Pages, không cần máy chủ |
| `README.md` | Tệp này |

Muốn xem ngoại tuyến: tải `index.html` về và mở bằng trình duyệt.

## Bản quyền

© Nam X. NGUYEN. Dữ liệu tổng hợp cho nghiên cứu cá nhân, không dùng cho mục đích thương mại. Văn bản pháp lý thuộc cơ quan ban hành; tiêu chuẩn và khung kiểm soát thuộc tổ chức ban hành tương ứng.

---

## English summary

VN Compliance Atlas is a single-page lookup of cybersecurity, personal data and AI regulations in Vietnam, Laos, Cambodia and the Philippines, mapped to NIST CSF 2.0, ISO/IEC 27001:2022, NIST SP 800-53, CIS Controls v8.1.2 and Vietnam's TCVN 14423:2026 and 1964 Index, and to a catalogue of 1,682 security products from 228 vendors. Data as of 25/12/2026. For reference only; not legal advice.

Open the portal: https://xnam2509.github.io/vn-compliance-atlas/
