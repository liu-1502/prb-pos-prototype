# Nguồn ảnh món

Ảnh tải từ Wikimedia Commons, dùng cho prototype. Mỗi file lưu dưới tên mã món. Bảng này áp dụng cho `till.html` (bản gốc); `till-v2.html` đã chuyển sang ảnh của PappaRich, xem mục cuối.

| Mã | File gốc trên Commons | Tác giả | Giấy phép |
|---|---|---|---|
| nlag | Nasi Lemak dengan Ayam Goreng Krispy dengan Sos chili.jpg | Meandkancil2020 | CC BY-SA 4.0 |
| nlb | Nasi lemak joh.jpg | مانفی | CC BY-SA 4.0 |
| ngk | MOZA Restaurant KL (2022) - nasi goreng kampung.jpg | Chainwit. | CC BY 4.0 |
| hainan | Hainanese chicken rice.jpg | Misaochan | CC BY 4.0 |
| mee | MOZA Restaurant KL (2022) - mee goreng mamak.jpg | Chainwit. | CC BY 4.0 |
| ckt | Char Kway Teow (1).jpg | Ardzun | CC BY-SA 4.0 |
| laksa | Asam Laksa.jpg | ProjectManhattan | CC BY-SA 3.0 |
| roti | Roti canai with dal in Kuala Lumpur, July 2014.jpg | Sunnya343 | CC BY-SA 4.0 |
| rtelur | Roti telur at the Iskandar Curry House at One Riverside (DSCF0295).jpg | Yu Chu Chin | CC BY-SA 4.0 |
| teh | Teh Tarik.jpg | Jonathan Lin | CC BY-SA 2.0 |
| kopi | Kopi O.jpg | Digital Terrorist | CC BY-SA 2.0 |
| milo | Hot Milo Denpasar Bali.JPG | Midori | CC BY 3.0 |

## Logo kênh giao hàng

| File | Ghi chú |
|---|---|
| grabfood.png | Logo GrabFood (bản nền xanh chữ trắng), nhãn hiệu của Grab. Người dùng cung cấp ngày 26/11/2026, thu về 144px. Chỉ dùng để chỉ kênh đặt hàng trong prototype nội bộ. |
| foodpanda.png | Logo foodpanda, nhãn hiệu của foodpanda. Người dùng cung cấp ngày 26/11/2026, thu về 144px. Chỉ dùng để chỉ kênh đặt hàng trong prototype nội bộ. |

## Menu, ảnh món và logo PappaRich (till-v2.html)

Lấy ngày 27/11/2026 từ trang menu công khai của PappaRich Singapore: https://www.papparich.com.sg/menu/

| Thứ | Ghi chú |
|---|---|
| `papparich/*.jpg` | 125 ảnh món, mỗi file mang mã món trong `MENU`. Ảnh gốc của PappaRich, đã cắt về 4:3 và thu còn 360×270. Bản quyền thuộc PappaRich; chỉ dùng trong prototype nội bộ làm cho chính PappaRich. |
| `papparich-logo.png` | Phần hình của logo PappaRich (cắt từ `logo.png` trên web, bỏ dòng chữ trắng bên dưới). Nhãn hiệu của PappaRich. |
| Tên món, nhóm món | Giữ đúng tên tiếng Anh, thứ tự và 10 nhóm như trên web. |
| Giá | **Không lấy từ web.** Trang web không đăng giá; mọi giá trong prototype là số tạm theo RM. |
| Màu brand | `#0b5144`, đo trên logo và trong CSS của web. |

## Logo ví điện tử (màn thanh toán, till-v2.html)

Tải ngày 28/11/2026 từ trang chính thức của từng ví, theo yêu cầu của người dùng. Chỉ dùng để chỉ phương thức thanh toán trong prototype nội bộ.

| File | Nguồn |
|---|---|
| ewallet-tng.png | Logo Touch 'n Go, nhãn hiệu của Touch 'n Go. Lấy từ `https://www.touchngo.com.my/images/webclip.gif` (apple-touch-icon của trang), đổi sang PNG, thu về 144px. Đây là logo thương hiệu Touch 'n Go, không phải icon riêng của app eWallet. |
| ewallet-alipay.png | Logo Alipay, nhãn hiệu của Ant Group. Lấy từ biểu tượng trang `https://www.alipay.com/` (`mdn.alipayobjects.com/rms/afts/file/A*7EyORZxdNDkAAAAAAAAAAAAAARQnAQ`, 2600×1950), cắt vùng giữa 640px, thu về 144px. |
| ewallet-wechatpay.png | Logo WeChat Pay, nhãn hiệu của Tencent. Lấy từ `https://pay.wechat.com/imgs/logo-small.e9caf3a4.png`, giữ nguyên 37×32 — trang chính thức không có bản lớn hơn. |
