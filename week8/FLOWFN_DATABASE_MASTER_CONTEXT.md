# FLOWFN – DATABASE MASTER CONTEXT
> **Tài liệu bàn giao ngữ cảnh Database cho AI và thành viên dự án**  
> Phiên bản: 1.0 | Ngày tổng hợp: 30/11/2026  
> Trạng thái: Database Blueprint đã chốt ở mức logic; chưa triển khai Database thực tế.

---

## 0. Mục đích và cách sử dụng tài liệu

Tài liệu này tổng hợp các nghiệp vụ, kiến trúc, entity, quy tắc dữ liệu, quyết định đã được xác nhận và trạng thái công việc Database của dự án FlowFN. Mục đích là giúp AI ở cuộc trò chuyện/dự án khác tiếp tục công việc mà không phải suy đoán hoặc hỏi lại các quyết định đã chốt.

**Thứ tự ưu tiên khi có khác biệt thông tin:**

1. Quyết định mới nhất được người dùng xác nhận trong cuộc trò chuyện.
2. Tài liệu Database Master Context này (ghi lại các quyết định đã xác nhận đến ngày 30/11/2026).
3. Báo cáo gốc `DACN_NHOM_64_13_11_v0.docx` – nguồn mô tả nghiệp vụ và phạm vi FlowFN.
4. `Plan.md` – nguồn quy định quy trình làm việc, các giai đoạn và nguyên tắc triển khai.

Nếu phát hiện mâu thuẫn, thiếu nghiệp vụ hoặc cần đổi thiết kế, **phải phân tích ảnh hưởng và đề xuất để người dùng xác nhận trước**. Không tự ý thay đổi nghiệp vụ hoặc biến giả định thành yêu cầu chính thức.

### Trạng thái cần nhớ
- Đã hoàn thành thiết kế logic các phần chính của Database Blueprint.
- Đã đối chiếu và xử lý 8 điểm tồn đọng của Giai đoạn 4.
- Đã cập nhật Entity List, ERD logic và Data Dictionary logic.
- Đã chốt công nghệ: PostgreSQL + Docker Desktop + Docker Compose + pgAdmin 4; làm việc nhóm theo hướng shared.
- **Chưa có SQL migration, chưa tạo database/schema/table, chưa chạy Docker, chưa cài đặt hoặc thay đổi môi trường máy.**
- Physical Data Dictionary đầy đủ cho tất cả cột và ERD vật lý cuối cùng vẫn cần hoàn thiện/rà soát trước khi tạo migration.
- Không được coi việc chốt công nghệ là sự cho phép cài đặt hoặc triển khai.

---

# 1. Tổng quan dự án FlowFN

## 1.1. Mục tiêu

FlowFN là website bán lẻ thiết bị công nghệ thông tin (CNTT) kết hợp quản lý dịch vụ hậu mãi. Doanh nghiệp nhập hàng từ nhà cung cấp/hãng sản xuất, lưu kho và bán trực tiếp cho người tiêu dùng; sau bán hàng quản lý đổi trả, bảo hành, sửa chữa nội bộ hoặc gửi hãng xử lý.

Hệ thống liên kết xuyên suốt:
- Danh mục, thương hiệu, sản phẩm và phiên bản cấu hình.
- Nhà cung cấp, nhập hàng, kho và Serial/IMEI.
- Giỏ hàng, đơn hàng, thanh toán mô phỏng.
- Đổi trả, hoàn tiền.
- Tra cứu bảo hành, yêu cầu hỗ trợ, phiếu dịch vụ.
- Chẩn đoán, sửa chữa, linh kiện thay thế, QC, RMA và bàn giao.
- Tài khoản, phân quyền và báo cáo.

## 1.2. Công nghệ ứng dụng

| Thành phần | Công nghệ |
|---|---|
| Frontend | React + TypeScript |
| Backend | Node.js + Express + TypeScript |
| DBMS | PostgreSQL |
| Container | Docker Desktop + Docker Compose |
| Quản trị DB | pgAdmin 4 |
| Công cụ khác theo báo cáo | Figma, Draw.io, Postman, Git/GitHub |

## 1.3. Phạm vi người dùng

- **Customer:** đăng ký/đăng nhập, xem sản phẩm, giỏ hàng, đặt hàng, thanh toán mô phỏng, yêu cầu đổi trả, tra cứu bảo hành và theo dõi dịch vụ. Chỉ truy cập dữ liệu thuộc quyền sở hữu của mình.
- **Staff:** nhân viên bán hàng, kho, kỹ thuật; thao tác trong phạm vi nhóm nghiệp vụ được gán.
- **Admin:** quản trị tài khoản, phân quyền, dữ liệu danh mục/sản phẩm và các chức năng quản trị/báo cáo.

Không xây dựng marketplace đa người bán. Không tích hợp trực tiếp hệ thống bảo hành trực tuyến của hãng; nhân viên FlowFN cập nhật trạng thái RMA thủ công.

---

# 2. Các luồng nghiệp vụ Database phải hỗ trợ

## 2.1. Retail Loop – nhập hàng đến bán hàng

1. Nhân viên tiếp nhận hàng từ nhà cung cấp.
2. Lập phiếu nhập hàng và các dòng hàng nhập.
3. Với sản phẩm bật cờ quản lý Serial/IMEI, ghi nhận Serial cho từng thiết bị.
4. Ghi nhận giao dịch kho và cập nhật tồn có thể bán.
5. Customer tìm kiếm sản phẩm, chọn ProductVariant, thêm vào giỏ.
6. Khi checkout, hệ thống kiểm tra tồn và tạo đơn/giữ chỗ.
7. Staff xác nhận, chuẩn bị hàng, đối chiếu Serial, xuất kho.
8. Ghi nhận thanh toán mô phỏng và trạng thái giao hàng.
9. Nếu đổi trả/hủy/hoàn tiền: ghi nhận hồ sơ, lịch sử, hoàn tiền và giao dịch kho tương ứng.

## 2.2. After-sales Loop – hậu mãi

1. Customer hoặc Staff tra cứu thiết bị bằng Serial/IMEI.
2. Kiểm tra lịch sử bán hàng và điều kiện bảo hành.
3. Tiếp nhận thiết bị, lập ServiceTicket, ghi hiện trạng và mô tả lỗi.
4. Kỹ thuật chẩn đoán và đề xuất hướng xử lý.
5. Có thể sửa chữa nội bộ, thay linh kiện hoặc lập RMA gửi hãng.
6. Ghi nhận phân công, lịch sử sửa chữa, linh kiện sử dụng và trạng thái.
7. Sau sửa chữa/nhận từ hãng, thực hiện QC.
8. Chỉ khi QC đạt mới được bàn giao (trừ trường hợp bàn giao trả máy không sửa theo quy tắc riêng).
9. Lưu lịch sử bàn giao và đóng phiếu khi đủ điều kiện.

## 2.3. Các quy tắc nghiệp vụ quan trọng

### Tài khoản và phân quyền
- Email và số điện thoại duy nhất toàn hệ thống theo nghiệp vụ hiện tại.
- Customer tự đăng ký; tài khoản Staff do Admin tạo và gán nhóm.
- Backend phải kiểm tra RBAC ở mọi yêu cầu; không chỉ ẩn chức năng trên giao diện.
- Không xóa cứng User đã phát sinh đơn hàng/phiếu dịch vụ; khóa hoặc vô hiệu hóa để giữ lịch sử.
- Mật khẩu băm bằng Argon2id; không lưu plain text, không ghi mật khẩu vào log.
- Chính sách mật khẩu trong báo cáo: 8–64 ký tự; có chữ hoa, chữ thường, số, ký tự đặc biệt; không có khoảng trắng đầu/cuối; không chứa email/số điện thoại/họ tên; không thuộc danh sách mật khẩu phổ biến/bị lộ. Backend kiểm tra lại toàn bộ.

### Sản phẩm và tồn kho
- Tách Product (sản phẩm cha) và ProductVariant (phiên bản cấu hình).
- ProductVariant là đơn vị thực tế được bán, tính tồn kho và đưa vào Order.
- Product có cờ `serial_managed`/quản lý Serial-IMEI. Nếu bật, mọi phiên bản của sản phẩm phải ghi Serial khi nhập/xuất; phụ kiện/linh kiện giá rẻ có thể quản lý số lượng.
- SKU duy nhất; giá bán > 0.
- Giá thay đổi chỉ áp dụng đơn hàng tạo sau; OrderItem giữ snapshot giá/thông tin tại thời điểm đặt.
- Sản phẩm/danh mục/thương hiệu đã phát sinh giao dịch không xóa cứng; chuyển ngừng hoạt động.
- Một nguồn dữ liệu tồn kho; không sửa trực tiếp số lượng tồn. Mọi nhập/xuất/điều chỉnh/đổi trả/sử dụng linh kiện phải ghi StockTransaction.
- Ngăn tồn kho âm; xử lý đồng thời bằng transaction, khóa dòng hoặc cập nhật có điều kiện.

### Đơn hàng và thanh toán
- Một Customer có một giỏ hàng đang hoạt động; không giữ tồn kho khi chỉ thêm vào giỏ.
- Chỉ giữ chỗ tồn kho tại checkout.
- Trạng thái đơn hàng và trạng thái thanh toán độc lập.
- Customer chỉ tự hủy khi đơn ở trạng thái mới đặt/chờ xác nhận; sau khi Staff xác nhận thì không tự hủy.
- Hủy hợp lệ giải phóng reservation đúng một lần; nếu đã thanh toán thì tạo refund mô phỏng theo quy tắc.
- Một đơn có thể có nhiều lần thử thanh toán; không đặt UNIQUE đơn giản trên `payments.order_id`.
- Có thể giới hạn một payment thành công cho mỗi đơn bằng partial unique index/logic tương ứng.
- Các thao tác tạo đơn + giữ chỗ phải atomic.
- API checkout cần idempotency để chống tạo đơn trùng khi retry.

### Đổi trả và hoàn tiền
- Có hồ sơ ReturnRequest, các dòng ReturnRequestItem, lịch sử, tệp đính kèm và phương án đổi hàng.
- Refund liên kết Order và Payment; có thể liên kết ReturnRequest.
- `refund_items` liên kết `order_item_id`, có thể liên kết `return_request_item_id`.
- Kiểm tra dòng refund thuộc đúng đơn của refund; return item thuộc đúng order item.
- Tổng refund không vượt số tiền đã thanh toán còn có thể hoàn.
- Tổng các refund item khớp số tiền refund; số lượng hoàn không vượt số lượng đã mua trừ số đã hoàn trước đó.
- Các kiểm tra liên dòng cần transaction/backend; CHECK đơn thuần không đủ.
- Một Serial không đồng thời có yêu cầu đổi trả đang mở và ServiceTicket đang mở.

### Bảo hành, sửa chữa, RMA
- Tra cứu bảo hành bằng Serial; Customer chỉ xem thiết bị thuộc đơn hàng của mình.
- `DeviceWarranty` lưu snapshot chính sách bảo hành tại thời điểm bán; thời hạn dựa trên ngày bắt đầu và số tháng bảo hành của sản phẩm.
- Full refund kết thúc hiệu lực bảo hành tương ứng nhưng không xóa snapshot/lịch sử.
- Một ServiceTicket có nhiều Repair (1:N).
- Một ServiceTicket có nhiều RMA (1:N).
- Khách từ chối báo giá: ServiceTicket chuyển luồng trả máy chưa sửa và đóng theo trạng thái phù hợp.
- Sửa chữa tính phí chỉ bắt đầu khi Customer đồng ý báo giá. Phải lưu kênh xác nhận, thời điểm và người ghi nhận.
- Một Repair có thể có nhiều RepairQuote; cần cơ chế xác định báo giá hiện hành (`is_current` hoặc giải pháp tương đương).
- Linh kiện thay thế dùng ProductVariant làm danh mục kho chung; không tạo bảng SparePart riêng.
- Linh kiện có Serial (ví dụ SSD, VGA, Mainboard) phải ghi Serial vào hồ sơ thiết bị; không phải mọi linh kiện đều bắt buộc Serial.
- Không đủ tồn linh kiện thì Repair chuyển `PENDING_PARTS`.
- RMA lưu từng lần cập nhật: người thực hiện, thời điểm, ghi chú.
- Vòng đời RMA dự kiến: Đã tạo → Đã gửi → Hãng đã nhận → Hãng đang xử lý → Hãng hoàn tất (sửa chữa/đổi mới/từ chối) → Đã nhận lại.
- Nếu hãng đổi mới: giữ Serial cũ, ghi Serial mới và liên kết hai Serial. Nếu từ chối: quay lại thông báo khách phương án/chi phí.
- QC sau sửa nội bộ hoặc nhận từ hãng; không đạt thì sửa tiếp.
- Không bàn giao thiết bị sau sửa nếu QC chưa đạt.
- Không đóng ServiceTicket nếu RMA liên quan còn mở.
- Một ServiceTicket có thể có nhiều lần bàn giao; phân biệt loại bàn giao và lần bàn giao cuối.

---

# 3. Quyết định kiến trúc đã được người dùng xác nhận

| Mã | Quyết định | Nội dung |
|---|---|---|
| DEC-01 | Catalog linh kiện | Không dùng Entity `SparePart`; dùng `ProductVariant` làm catalog/tồn kho thống nhất cho hàng bán và linh kiện |
| DEC-02 | Snapshot bảo hành | `Product.warranty_months`; khi bán lưu snapshot trong `DeviceWarranty` |
| DEC-03 | Giỏ hàng | Một cart đang hoạt động cho mỗi Customer đăng nhập; không reserve stock ở cart; reserve khi checkout |
| DEC-04 | RMA đổi mới | Giữ Serial cũ và Serial mới, liên kết hai Serial |
| DEC-05 | ServiceTicket–RMA | Một ServiceTicket có nhiều RMA (1:N) |
| DEC-06 | ServiceTicket–Repair | Một ServiceTicket có nhiều Repair (1:N) |
| DEC-07 | Handover | Một ServiceTicket có nhiều Handover; có `handover_type`, `is_final` |
| DEC-08 | RepairQuote | Một Repair có nhiều RepairQuote; xác định quote hiện hành bằng `is_current` hoặc cơ chế tương đương |
| DEC-09 | Shipment | Một CustomerOrder có thể có nhiều Shipment (Extension) |
| DEC-10 | Refund item | `refund_items` có `order_item_id`, `return_request_item_id` tùy chọn |
| DEC-11 | Refund và warranty | Full refund chấm dứt hiệu lực bảo hành tương ứng, vẫn giữ snapshot |
| DEC-12 | Primary key | Dùng UUID cho PK |
| DEC-13 | Tiền | Dùng `NUMERIC(14,2)` |
| DEC-14 | Thời gian | Dùng `TIMESTAMPTZ` |
| DEC-15 | Status | Dùng `VARCHAR` + `CHECK` thay vì PostgreSQL ENUM ở giai đoạn này |
| DEC-16 | Xóa dữ liệu | Soft delete/disable với dữ liệu đã tham gia giao dịch |
| DEC-17 | User lịch sử | Không hard-delete User đã có lịch sử; giữ actor của audit |
| DEC-18 | Idempotency | Unique theo User + Operation + Key |
| DEC-19 | Refund consistency | `refund_items.return_request_item_id` phải thuộc đúng `order_item_id` |
| DEC-20 | StockTransaction source | Source FK theo `transaction_type`; không áp dụng XOR toàn cục |
| DEC-21 | QualityCheck source | `quality_checks` phải có đúng một nguồn: `repair_id` hoặc `rma_id` (XOR CHECK) |

---

# 4. Danh sách Entity hiện tại

> Danh sách dưới đây là danh sách logic đã cập nhật sau rà soát Giai đoạn 4. Không tự ý đổi tên/bỏ/thêm bảng trước khi đánh giá ảnh hưởng. Tên bảng dùng snake_case, số nhiều.

## 4.1. Core – phạm vi chính

### A. Tài khoản và phân quyền
1. `users`
2. `roles`
3. `permissions`
4. `user_roles`
5. `role_permissions`
6. `staff_groups`
7. `audit_logs`

### B. Danh mục và sản phẩm
8. `categories`
9. `brands`
10. `products`
11. `product_variants`

### C. Nhà cung cấp và nhập hàng
12. `suppliers`
13. `purchase_orders`
14. `purchase_order_items`

### D. Kho và Serial
15. `inventories`
16. `serials`
17. `stock_transactions`
18. `stock_reservations`
19. `stock_reservation_items`
20. `stock_reservation_serials`
21. `serial_status_histories`

### E. Giỏ hàng, đơn hàng, thanh toán
22. `carts`
23. `cart_items`
24. `customer_orders`
25. `order_items`
26. `order_item_serials`
27. `order_status_histories`
28. `payments`
29. `refunds`
30. `refund_items`

### F. Đổi trả
31. `return_requests`
32. `return_request_items`
33. `return_status_histories`
34. `return_replacements`
35. `return_attachments`

### G. Bảo hành và tiếp nhận dịch vụ
36. `service_requests`
37. `device_warranties`
38. `service_tickets`
39. `service_ticket_histories`

### H. Chẩn đoán, sửa chữa, linh kiện và QC
40. `diagnoses`
41. `repairs`
42. `repair_histories`
43. `repair_assignments`
44. `repair_parts`
45. `repair_quotes`
46. `quality_checks`
47. `quality_check_items`

### I. RMA và bàn giao
48. `rmas`
49. `rma_histories`
50. `serial_replacements`
51. `handovers`

### J. Hỗ trợ kỹ thuật
52. `idempotency_keys`

## 4.2. Extension – chức năng mở rộng/chưa phải Core

1. `vouchers`
2. `voucher_usages`
3. `shipping_fee_rules`
4. `shipments`
5. `membership_tiers`
6. `loyalty_accounts`
7. `loyalty_transactions`
8. `notifications`
9. `delivery_exception_cases`
10. `delivery_exception_histories`

**Lưu ý:** các chức năng mở rộng như voucher, phí vận chuyển, hạng thành viên, hồ sơ giao hàng không thành công có trạng thái “Đang cập nhật” trong tài liệu nghiệp vụ; chưa có đủ mô tả API/UI/kiểm thử. Giữ ở Extension, không đưa vào Core mặc định.

---

# 5. Vai trò và mục đích của các Entity

| Nhóm | Entity | Mục đích chính |
|---|---|---|
| Account | `users` | Thông tin tài khoản, đăng nhập, trạng thái |
| Account | `roles`, `permissions` | Danh mục vai trò và quyền |
| Account | `user_roles`, `role_permissions` | Quan hệ N-N user-role và role-permission |
| Account | `staff_groups` | Nhóm nghiệp vụ Staff: bán hàng/kho/kỹ thuật |
| Account | `audit_logs` | Ghi nhận hành động quan trọng |
| Catalog | `categories` | Cây danh mục cha-con |
| Catalog | `brands` | Thương hiệu |
| Catalog | `products` | Sản phẩm cha, chính sách bảo hành, cờ quản lý Serial |
| Catalog | `product_variants` | SKU/cấu hình/giá bán; đơn vị bán và quản lý tồn |
| Purchasing | `suppliers` | Nhà cung cấp |
| Purchasing | `purchase_orders` | Phiếu nhập/đơn mua hàng |
| Purchasing | `purchase_order_items` | Dòng hàng nhập |
| Inventory | `inventories` | Số lượng tồn theo ProductVariant/kho (thiết kế hiện tại) |
| Inventory | `serials` | Định danh từng thiết bị |
| Inventory | `stock_transactions` | Sổ giao dịch nhập/xuất/điều chỉnh kho |
| Inventory | `stock_reservations` | Phiếu giữ chỗ tồn |
| Inventory | `stock_reservation_items` | Các dòng ProductVariant được giữ |
| Inventory | `stock_reservation_serials` | Serial cụ thể được giữ |
| Inventory | `serial_status_histories` | Lịch sử trạng thái Serial |
| Cart/Order | `carts`, `cart_items` | Giỏ hàng và các dòng giỏ |
| Cart/Order | `customer_orders`, `order_items` | Đơn hàng và snapshot từng dòng |
| Cart/Order | `order_item_serials` | Liên kết thiết bị Serial đã giao với dòng đơn |
| Cart/Order | `order_status_histories` | Lịch sử trạng thái đơn |
| Payment | `payments` | Các lần thử/ghi nhận thanh toán |
| Payment | `refunds`, `refund_items` | Hoàn tiền và phân bổ số tiền/số lượng hoàn |
| Return | `return_requests`, `return_request_items` | Yêu cầu đổi trả và các mặt hàng |
| Return | `return_status_histories` | Lịch sử trạng thái đổi trả |
| Return | `return_replacements` | Thiết bị/phiên bản đổi thay thế |
| Return | `return_attachments` | Ảnh/tệp bằng chứng đổi trả |
| Warranty | `service_requests` | Yêu cầu hỗ trợ/tiếp nhận ban đầu |
| Warranty | `device_warranties` | Snapshot bảo hành theo thiết bị đã bán |
| Service | `service_tickets` | Phiếu dịch vụ hậu mãi |
| Service | `service_ticket_histories` | Lịch sử trạng thái phiếu |
| Repair | `diagnoses` | Kết quả chẩn đoán |
| Repair | `repairs` | Lần sửa chữa thuộc phiếu dịch vụ |
| Repair | `repair_histories` | Lịch sử trạng thái sửa chữa |
| Repair | `repair_assignments` | Lịch sử/phân công kỹ thuật viên |
| Repair | `repair_parts` | Linh kiện sử dụng trong sửa chữa |
| Repair | `repair_quotes` | Báo giá và quyết định Customer |
| QC | `quality_checks` | Lần kiểm tra chất lượng, nguồn Repair hoặc RMA |
| QC | `quality_check_items` | Các tiêu chí kiểm tra QC |
| RMA | `rmas` | Hồ sơ gửi hãng |
| RMA | `rma_histories` | Lịch sử cập nhật RMA |
| RMA | `serial_replacements` | Liên kết Serial cũ–mới khi hãng đổi thiết bị |
| Handover | `handovers` | Các lần bàn giao thiết bị cho khách |
| Technical | `idempotency_keys` | Chống xử lý lặp request quan trọng |

---

# 6. ERD logic – các quan hệ quan trọng

Các sơ đồ logic đã được xây dựng theo nhóm. Dưới đây là các quan hệ cốt lõi để tái dựng/kiểm tra ERD. Đây là mô tả logic; trước khi physical implementation phải xác minh chính xác tên FK, optionality và cardinality.

## 6.1. Account, catalog, purchasing, inventory

```mermaid
erDiagram
    USERS ||--o{ USER_ROLES : has
    ROLES ||--o{ USER_ROLES : assigned
    ROLES ||--o{ ROLE_PERMISSIONS : grants
    PERMISSIONS ||--o{ ROLE_PERMISSIONS : included
    USERS ||--o{ AUDIT_LOGS : performs

    CATEGORIES o|--o{ CATEGORIES : parent_of
    CATEGORIES ||--o{ PRODUCTS : classifies
    BRANDS ||--o{ PRODUCTS : brands
    PRODUCTS ||--o{ PRODUCT_VARIANTS : has

    SUPPLIERS ||--o{ PURCHASE_ORDERS : supplies
    PURCHASE_ORDERS ||--|{ PURCHASE_ORDER_ITEMS : contains
    PRODUCT_VARIANTS ||--o{ PURCHASE_ORDER_ITEMS : ordered

    PRODUCT_VARIANTS ||--o| INVENTORIES : stock_summary
    PRODUCT_VARIANTS ||--o{ SERIALS : identifies
    PURCHASE_ORDER_ITEMS ||--o{ SERIALS : received_as
    SERIALS ||--o{ SERIAL_STATUS_HISTORIES : history
    PRODUCT_VARIANTS ||--o{ STOCK_TRANSACTIONS : ledger
    USERS ||--o{ STOCK_TRANSACTIONS : records
```

## 6.2. Cart, order, payment, return

```mermaid
erDiagram
    USERS ||--o{ CARTS : owns
    CARTS ||--o{ CART_ITEMS : contains
    PRODUCT_VARIANTS ||--o{ CART_ITEMS : selected

    USERS ||--o{ CUSTOMER_ORDERS : places
    CUSTOMER_ORDERS ||--|{ ORDER_ITEMS : contains
    PRODUCT_VARIANTS ||--o{ ORDER_ITEMS : ordered
    ORDER_ITEMS ||--o{ ORDER_ITEM_SERIALS : fulfilled_by
    SERIALS ||--o{ ORDER_ITEM_SERIALS : assigned

    CUSTOMER_ORDERS ||--o{ ORDER_STATUS_HISTORIES : history
    CUSTOMER_ORDERS ||--o{ PAYMENTS : payment_attempts
    PAYMENTS ||--o{ REFUNDS : refunded_by
    CUSTOMER_ORDERS ||--o{ REFUNDS : refund_for
    REFUNDS ||--|{ REFUND_ITEMS : allocates
    ORDER_ITEMS ||--o{ REFUND_ITEMS : refunded_item

    CUSTOMER_ORDERS ||--o{ RETURN_REQUESTS : return_requests
    RETURN_REQUESTS ||--|{ RETURN_REQUEST_ITEMS : contains
    RETURN_REQUESTS ||--o{ RETURN_STATUS_HISTORIES : history
    RETURN_REQUESTS ||--o{ RETURN_ATTACHMENTS : evidence
    RETURN_REQUESTS ||--o{ RETURN_REPLACEMENTS : replacement
```

## 6.3. Warranty, service, repair, RMA, QC, handover

```mermaid
erDiagram
    SERIALS ||--o| DEVICE_WARRANTIES : warranty
    USERS ||--o{ SERVICE_REQUESTS : submits
    SERVICE_REQUESTS ||--o| SERVICE_TICKETS : becomes
    SERIALS ||--o{ SERVICE_TICKETS : serviced_device
    SERVICE_TICKETS ||--o{ SERVICE_TICKET_HISTORIES : history

    SERVICE_TICKETS ||--o{ DIAGNOSES : diagnosed
    SERVICE_TICKETS ||--o{ REPAIRS : has
    REPAIRS ||--o{ REPAIR_HISTORIES : history
    REPAIRS ||--o{ REPAIR_ASSIGNMENTS : assigned
    REPAIRS ||--o{ REPAIR_PARTS : consumes
    PRODUCT_VARIANTS ||--o{ REPAIR_PARTS : part
    REPAIRS ||--o{ REPAIR_QUOTES : quotes

    SERVICE_TICKETS ||--o{ RMAS : sends
    RMAS ||--o{ RMA_HISTORIES : history
    RMAS ||--o| SERIAL_REPLACEMENTS : replaces
    SERIALS ||--o{ SERIAL_REPLACEMENTS : old_serial
    SERIALS ||--o{ SERIAL_REPLACEMENTS : new_serial

    REPAIRS ||--o{ QUALITY_CHECKS : repair_qc
    RMAS ||--o{ QUALITY_CHECKS : rma_qc
    QUALITY_CHECKS ||--o{ QUALITY_CHECK_ITEMS : checklist
    SERVICE_TICKETS ||--o{ HANDOVERS : handover
```

**Ghi chú ERD:**
- `quality_checks` có đúng một trong `repair_id` hoặc `rma_id` (XOR).
- `serial_replacements.rma_id` unique; `new_serial_id` unique; Serial cũ khác Serial mới.
- Một RMA có thể không có SerialReplacement nếu hãng sửa lại thiết bị cũ hoặc không đổi mới.
- `handovers.quality_check_id` có thể NULL trong trường hợp trả máy không sửa; bàn giao thiết bị sau sửa chữa phải tham chiếu QC đạt.
- Các quan hệ trên là logical ERD, không thay thế việc rà soát physical FK cuối cùng.

---

# 7. Quy ước thiết kế vật lý đã thống nhất

| Hạng mục | Quy ước |
|---|---|
| PK | UUID |
| Tiền | `NUMERIC(14,2)` |
| Thời gian | `TIMESTAMPTZ` |
| Số lượng | `INTEGER` (cần CHECK không âm/dương tùy cột) |
| Status | `VARCHAR` + `CHECK` |
| Mô tả dài | `TEXT` |
| Tên bảng/cột | `snake_case`; bảng số nhiều |
| Soft delete | `deleted_at` hoặc cờ trạng thái ở entity phù hợp; không áp dụng máy móc cho mọi bảng |
| Audit | `created_at`, `updated_at`, actor khi cần |
| Giá bán lịch sử | Snapshot trong `order_items` |
| Bảo hành lịch sử | Snapshot trong `device_warranties` |

### 7.1. Các trường/cơ chế cần lưu ý
- `users.email`, `users.phone`: unique theo nghiệp vụ đã nêu.
- `product_variants.sku`: unique.
- `carts.customer_id`: chỉ bảo đảm một cart đang hoạt động; nếu lưu nhiều cart lịch sử thì dùng partial unique index cho cart active.
- `payments.order_id`: không unique toàn cột; nhiều lần thử thanh toán được phép.
- Payment thành công: giới hạn tối đa một lần thành công cho một Order bằng partial unique index/logic phù hợp.
- `categories`: unique tên trong cùng cấp; parent NULL cần xử lý bằng unique index phù hợp (ví dụ `NULLS NOT DISTINCT` hoặc index expression/partial indexes tùy phiên bản PostgreSQL).
- `quality_checks`: XOR giữa `repair_id` và `rma_id`.
- `serial_replacements`: `rma_id` unique, `new_serial_id` unique, old != new.
- `idempotency_keys`: unique theo user + operation + key.
- `stock_transactions`: có các FK nguồn theo loại giao dịch; không đặt XOR toàn cục vì một transaction có thể tham chiếu các chứng từ khác nhau theo loại.
- `refund_items`: đảm bảo refund item và return item thuộc đúng order item qua validation trong transaction/backend hoặc cấu trúc FK phù hợp.

---

# 8. Data Integrity – nguyên tắc bắt buộc

## 8.1. Primary Key và Foreign Key
- Mọi bảng nghiệp vụ có PK UUID.
- FK thể hiện quan hệ; rà soát index cho FK vì PostgreSQL không tự động tạo index trên mọi cột FK.
- CASCADE chỉ dùng cho bảng phụ thuộc thuần túy/junction khi xóa cha là hợp lệ.
- RESTRICT/NO ACTION cho dữ liệu giao dịch, lịch sử, chứng từ, Serial và actor quan trọng.
- Không xóa User, Order, Payment, StockTransaction, Return, ServiceTicket, Repair, RMA đã tham gia lịch sử.

## 8.2. Unique
- Email, phone, SKU.
- Quan hệ user-role, role-permission không trùng.
- Một cart active/Customer.
- Một payment success/Order (partial unique).
- Idempotency key theo User + Operation + Key.
- Ràng buộc riêng của SerialReplacement và RepairQuote hiện hành.

## 8.3. CHECK / NOT NULL
Các ví dụ cần áp dụng khi chuyển physical:
- Giá, tiền, số lượng không âm; giá bán phải > 0.
- `quantity > 0` với các dòng giao dịch cần số lượng dương.
- Ngày kết thúc không trước ngày bắt đầu.
- Status chỉ nhận giá trị hợp lệ theo từng bảng.
- `quality_checks`: đúng một nguồn Repair/RMA.
- Không cho Serial cũ bằng Serial mới.
- Trường bắt buộc nghiệp vụ dùng NOT NULL.
- CHECK không thể tự kiểm tra tổng hợp nhiều dòng/bảng.

## 8.4. Quy tắc liên dòng/liên bảng
Phải kiểm tra bằng transaction, backend hoặc cơ chế phù hợp:
- Tổng số lượng reservation không vượt tồn khả dụng.
- Không xuất một Serial đã xuất/đang được giữ ở reservation khác.
- Refund không vượt số tiền đã thanh toán còn lại.
- Refund quantity không vượt số lượng đã mua còn được hoàn.
- Return item thuộc đúng OrderItem.
- Customer chỉ đọc dữ liệu sở hữu.
- Không bàn giao sau sửa nếu QC chưa PASS.
- Không đóng ServiceTicket khi RMA liên quan còn mở.
- Một Serial không có đồng thời ReturnRequest mở và ServiceTicket mở.
- RMA đổi mới phải liên kết Serial cũ/mới hợp lệ.

---

# 9. Index – định hướng

Không tạo index trên mọi cột. Tạo dựa theo truy vấn thực tế và đo lường.

## 9.1. Các nhóm index dự kiến
- `users`: unique email, unique phone; index các cột phục vụ tìm kiếm tài khoản nếu thực tế dùng.
- `categories`: parent id, unique tên cùng cấp.
- `products`: category_id, brand_id, trạng thái hiển thị.
- `product_variants`: unique SKU, product_id, các trường lọc cấu hình/giá nếu truy vấn thường xuyên.
- `serials`: unique serial_number/IMEI; product_variant_id; status; liên kết đơn hàng/bảo hành nếu có.
- `inventories`: unique theo ProductVariant (và warehouse nếu mô hình nhiều kho được xác nhận).
- `stock_transactions`: product_variant_id + created_at; source document FKs theo nhu cầu tra cứu.
- `customer_orders`: user_id + created_at; status + created_at; order code unique.
- `order_items`: order_id.
- `payments`: order_id + created_at; partial unique cho payment thành công.
- `return_requests`: order_id, customer_id, status, created_at.
- `service_tickets`: serial_id, customer_id, status, received_at.
- `repairs`: service_ticket_id, status.
- `rmas`: service_ticket_id, status.
- Các bảng history: parent_id + created_at.
- Các bảng assignment: repair_id, staff_id, thời gian.
- `idempotency_keys`: unique user_id + operation + key; có thể index expires_at nếu cần dọn dữ liệu.

## 9.2. Quy tắc
- PK/UNIQUE thường tự tạo index.
- PostgreSQL không tự động index mọi FK.
- Cần kiểm tra query plan và tần suất truy vấn trước khi thêm index tối ưu.
- Tránh index thừa làm chậm INSERT/UPDATE.

---

# 10. Transaction và xử lý đồng thời

Mọi nghiệp vụ thay đổi nhiều bảng cần transaction để tránh dữ liệu dở dang.

| Nhóm | Các thao tác phải atomic (logic) |
|---|---|
| Nhập hàng | Cập nhật PO/PO items, inventory, serials, stock_transactions |
| Checkout | Kiểm tra giá/tồn, tạo Order/OrderItems, tạo Reservation/ReservationItems/ReservationSerials |
| Staff xác nhận/xuất hàng | Cập nhật Order, xác nhận Serial, giảm tồn, StockTransaction, giải phóng/chuyển reservation, ghi history |
| Hủy đơn | Đổi trạng thái, release reservation đúng một lần, trả Serial về trạng thái phù hợp, history, refund nếu cần |
| Payment | Ghi payment attempt và cập nhật trạng thái thanh toán theo kết quả |
| Refund | Tạo refund/refund_items, kiểm tra giới hạn hoàn, cập nhật trạng thái payment/order nếu quy tắc yêu cầu |
| Return | Tạo request/items, kiểm tra điều kiện, nhận hàng, giao dịch kho/Serial, refund hoặc replacement, history |
| Service intake | Kiểm tra quyền sở hữu/Serial/trạng thái, tạo request/ticket, cập nhật Serial/status/history |
| Repair parts | Kiểm tra tồn/Serial linh kiện, xuất kho, ghi repair_parts, stock_transactions, cập nhật repair |
| RMA | Tạo/cập nhật RMA, lịch sử, Serial trạng thái; nhận hàng và replacement khi có |
| QC/Handover | Ghi QC + checklist; chỉ cho handover khi QC đạt; ghi handover và trạng thái ticket/Serial |

### 10.1. Concurrency
- Dùng row-level locking (`SELECT ... FOR UPDATE`) hoặc conditional update khi tranh chấp tồn kho/Serial.
- Dùng idempotency cho API có thể retry.
- Thực hiện lock theo thứ tự nhất quán để giảm deadlock.
- READ COMMITTED + explicit locks/conditional updates là baseline đề xuất.
- Không bật SERIALIZABLE toàn hệ thống; chỉ cân nhắc cho nghiệp vụ cụ thể nếu cần.
- Quy trình RMA kéo dài nhiều ngày không giữ một transaction dài; mỗi lần cập nhật là transaction nhỏ độc lập, có history.

---

# 11. Lịch sử và trạng thái

Giữ trạng thái hiện tại trên bảng chính và lịch sử ở bảng riêng cho các quy trình cần audit.

| Entity | Current status | History |
|---|---|---|
| `customer_orders` | order status | `order_status_histories` |
| `serials` | serial status | `serial_status_histories` |
| `inventories` | số lượng tổng hợp | `stock_transactions` là sổ biến động |
| `return_requests` | return status | `return_status_histories` |
| `service_tickets` | ticket status | `service_ticket_histories` |
| `repairs` | repair status | `repair_histories` |
| `rmas` | RMA status | `rma_histories` |
| `repair_assignments` | phân công hiện tại/lịch sử | lưu mỗi lần phân công thành bản ghi riêng |
| `repair_quotes` | quote và quyết định khách | lưu người, thời điểm, kênh đồng ý/từ chối |
| `quality_checks` | kết quả QC | mỗi lần kiểm tra là bản ghi riêng, kèm checklist |

### 11.1. Status Repair đã bổ sung
- `PENDING_PARTS`
- `IN_PROGRESS`
- `WAITING_QC`
- `COMPLETED`
- `CANCELLED`

Có thể còn các trạng thái khởi tạo/chờ xử lý khác theo physical status catalog; phải rà soát với workflow trước khi chốt CHECK constraint.

### 11.2. ServiceTicket
Đã bổ sung/ghi nhận các trạng thái:
- `WAITING_CUSTOMER_APPROVAL`
- `RETURNING_UNREPAIRED`
- `CLOSED_UNREPAIRED`

Khi Customer từ chối báo giá, ticket chuyển luồng trả máy chưa sửa và đóng theo quy tắc. Lưu quyết định, thời điểm, kênh, người ghi nhận trong `repair_quotes`/cấu trúc đã thiết kế.

### 11.3. RMA
Lịch sử mỗi lần cập nhật phải có actor, timestamp và note. RMA không được coi là một thao tác đơn lẻ; là quy trình kéo dài, cập nhật nhiều lần.

### 11.4. QC
- `quality_checks` lưu kết quả tổng thể.
- `quality_check_items` lưu tiêu chí/checklist.
- PASS chỉ khi các tiêu chí bắt buộc đạt.
- QC không đạt thì không bàn giao sau sửa; quay lại sửa/xử lý.

---

# 12. Các điểm Giai đoạn 4 đã rà soát và xử lý

| Mã | Vấn đề | Kết luận |
|---|---|---|
| G4-01 | Bằng chứng đổi trả | Bổ sung `return_attachments` vào Core |
| G4-02 | Trạng thái Repair | Bổ sung `PENDING_PARTS`, `IN_PROGRESS`, `WAITING_QC`, `COMPLETED`, `CANCELLED` |
| G4-03 | Khách từ chối báo giá | Bổ sung `WAITING_CUSTOMER_APPROVAL`, `RETURNING_UNREPAIRED`, `CLOSED_UNREPAIRED`; lưu quyết định/kênh/thời gian/actor |
| G4-04 | Checklist QC | Bổ sung `quality_check_items`; QC PASS phụ thuộc tiêu chí bắt buộc |
| G4-05 | Refund items | Hoàn thiện liên kết và validation refund/order/return/quantity/amount |
| G4-06 | KPI hậu mãi | Xác định KPI tính từ giao dịch, không nhập tay |
| G4-07 | Giao hàng không thành công/khách không nhận | `delivery_exception_cases`, `delivery_exception_histories` thuộc Extension |
| G4-08 | Nhập hàng nhiều đợt | DACN chưa mô tả một PO có nhiều lần nhận; Core hiện giữ đơn giản. Nếu giao nhiều đợt, tạm tạo PO riêng cho mỗi đợt; không thêm `purchase_receipts` khi chưa có yêu cầu |

## 12.1. KPI hậu mãi đã xác định
- Số lượng ServiceTicket.
- Thời gian xử lý trung bình của ticket đã hoàn tất: `closed_at - received_at`.
- Tỷ lệ sửa chữa nội bộ.
- Tỷ lệ RMA.
- Thời gian RMA trung bình đã hoàn tất: `received_back_at - sent_at`.
- Tỷ lệ QC đạt ngay lần đầu.

Các KPI được tổng hợp từ dữ liệu nghiệp vụ; không nhập tay vào bảng báo cáo.

---

# 13. Các điểm rà soát ERD/Data Dictionary DB-01 đến DB-14 đã chốt

| Mã | Nội dung đã chốt |
|---|---|
| DB-01 | Một ServiceTicket có nhiều Handover; có `handover_type`, `is_final` |
| DB-02 | Một Repair có nhiều RepairQuote; dùng `is_current` hoặc cơ chế tương đương |
| DB-03 | Một CustomerOrder có nhiều Shipment (Extension) |
| DB-04 | `refund_items` có `order_item_id`, optional `return_request_item_id` |
| DB-05 | Full refund kết thúc hiệu lực warranty liên quan, nhưng giữ snapshot |
| DB-06 | UUID PK |
| DB-07 | NUMERIC(14,2) |
| DB-08 | TIMESTAMPTZ |
| DB-09 | VARCHAR + CHECK cho status |
| DB-10 | Soft delete/disable cho dữ liệu giao dịch |
| DB-11 | Không hard-delete User có history; giữ audit actor |
| DB-12 | Idempotency unique User + Operation + Key |
| DB-13 | `refund_items.return_request_item_id` phải thuộc đúng `order_item_id` |
| DB-14 | StockTransaction source FK theo transaction_type; không dùng XOR toàn cục |

---

# 14. Bảo mật dữ liệu

- Mật khẩu: Argon2id; không lưu plaintext, không log.
- RBAC: Customer/Staff/Admin; Staff phân nhóm bán hàng/kho/kỹ thuật.
- Backend kiểm tra quyền và quyền sở hữu cho mọi API.
- Customer chỉ đọc Order, Return, Serial/DeviceWarranty, ServiceTicket thuộc mình.
- Không trả dữ liệu tồn kho nội bộ, giá nhập, nhà cung cấp hoặc báo cáo cho Customer.
- Không tin `user_id` do Client truyền lên; lấy user từ token/session đã xác thực.
- Parameterized queries/ORM binding; validate input ở Backend.
- Không log password, token, secret hoặc dữ liệu cá nhân không cần thiết.
- DB credentials để trong `.env`, không commit.
- Hạn chế expose port Database ra mạng công cộng.
- Audit log cho thao tác quản trị và nghiệp vụ quan trọng.
- Backup định kỳ và kiểm tra restore.
- Đề xuất DB roles: `flowfn_admin`, `flowfn_app`, `flowfn_readonly`; phân quyền tối thiểu cần thiết.
- Soft delete/disable thay vì xóa lịch sử giao dịch.

---

# 15. Đối chiếu phạm vi Database với nghiệp vụ

| Nghiệp vụ | Entity chính | Trạng thái |
|---|---|---|
| Đăng ký/đăng nhập/profile | `users`, `roles`, `user_roles` | Thiết kế logic |
| RBAC và nhóm Staff | `roles`, `permissions`, `user_roles`, `role_permissions`, `staff_groups` | Thiết kế logic |
| Danh mục/thương hiệu | `categories`, `brands` | Thiết kế logic |
| Sản phẩm/Variant | `products`, `product_variants` | Thiết kế logic |
| Nhà cung cấp/nhập hàng | `suppliers`, `purchase_orders`, `purchase_order_items` | Thiết kế logic |
| Tồn kho/Serial | `inventories`, `serials`, `stock_transactions`, reservation tables | Thiết kế logic |
| Giỏ hàng/checkout | `carts`, `cart_items`, `customer_orders`, `order_items`, reservation tables | Thiết kế logic |
| Thanh toán/refund | `payments`, `refunds`, `refund_items` | Thiết kế logic |
| Đổi trả | `return_requests`, items, histories, replacements, attachments | Thiết kế logic |
| Tra cứu bảo hành | `device_warranties`, `serials`, `order_item_serials` | Thiết kế logic |
| Tiếp nhận dịch vụ | `service_requests`, `service_tickets`, histories | Thiết kế logic |
| Chẩn đoán/sửa chữa | `diagnoses`, `repairs`, histories, assignments, quotes | Thiết kế logic |
| Linh kiện thay thế | `repair_parts`, `product_variants`, stock tables, `serials` | Thiết kế logic |
| RMA | `rmas`, `rma_histories`, `serial_replacements` | Thiết kế logic |
| QC | `quality_checks`, `quality_check_items` | Thiết kế logic |
| Bàn giao | `handovers` | Thiết kế logic |
| Báo cáo | Truy vấn tổng hợp từ bảng giao dịch | Không cần bảng KPI nhập tay |
| Voucher/vận chuyển/hạng thành viên | Extension entities | Chưa triển khai; cần xác nhận phạm vi |
| Delivery exception | Extension entities | Chưa triển khai; cần xác nhận phạm vi |

**Lưu ý:** đây là đối chiếu theo thiết kế logic đã làm, không phải tuyên bố đã kiểm thử mọi API/FR/UC. Giai đoạn 4 đã xử lý các điểm tồn đọng được liệt kê; bảng đối chiếu chi tiết từng FR/UC vẫn cần đối chiếu trực tiếp với bản FR/UC mới nhất nếu có.

---

# 16. Công nghệ và kế hoạch triển khai đã chốt

## 16.1. Kiến trúc môi trường Development

- PostgreSQL chạy trong Docker container.
- pgAdmin 4 chạy trong Docker container.
- Docker Compose quản lý hai dịch vụ.
- Giai đoạn đầu Backend và Frontend chạy trực tiếp trên máy host.
- Backend host kết nối PostgreSQL qua `localhost:5432`.
- Nếu Backend sau này chạy trong cùng Compose network, dùng hostname service PostgreSQL và port nội bộ `5432`, không dùng `localhost`.
- Docker Volume giữ dữ liệu PostgreSQL qua lần restart/recreate container.
- Làm việc nhóm theo hướng shared: thống nhất cấu hình Compose, `.env.example`, migrations và seeds trong Git; mỗi thành viên có `.env` riêng và volume/database local riêng trừ khi nhóm quyết định dùng một DB shared từ xa.

## 16.2. Cấu hình đề xuất đã thống nhất ở mức kiến trúc

| Hạng mục | Giá trị đề xuất |
|---|---|
| DBMS | PostgreSQL |
| DB name | `flowfn_db` |
| Schema | `public` |
| PostgreSQL port | `5432` |
| pgAdmin port | `5050` |
| Quản lý container | Docker Desktop + Docker Compose |
| Quản trị DB | pgAdmin 4 |

Các giá trị trên là cấu hình đề xuất đã thống nhất về hướng triển khai; có thể điều chỉnh nếu phát hiện xung đột port hoặc yêu cầu môi trường.

## 16.3. Cấu trúc thư mục đề xuất

```text
FlowFN/
├── backend/
├── frontend/
└── database/
    ├── docker-compose.yml
    ├── .env.example
    ├── .gitignore
    ├── migrations/
    ├── seeds/
    ├── scripts/
    └── backups/
```

- `.env` chứa secrets, không commit.
- `.env.example` commit để chia sẻ cấu hình mẫu.
- Migrations là nguồn lịch sử thay đổi schema.
- Seeds chứa dữ liệu khởi tạo/mẫu.
- Backups không nên đưa dữ liệu nhạy cảm lên Git.

## 16.4. Máy hiện tại (theo thông tin người dùng)
- Windows.
- Đã cài SQL Server và SSMS.
- Docker Desktop chưa cài tại thời điểm chốt.
- Chưa xác nhận PostgreSQL/pgAdmin được cài trực tiếp; phương án chọn là chạy bằng container.
- Không cần gỡ SQL Server/SSMS. SQL Server thường dùng 1433, PostgreSQL 5432; có thể cùng tồn tại nếu không có cấu hình xung đột khác.
- Chưa kiểm tra phiên bản Windows, WSL2, virtualization, RAM/disk hay port thực tế.

---

# 17. Những việc còn lại – lộ trình tiếp theo

## 17.1. Trước khi triển khai
1. Rà soát lại ERD logic: cardinality, optionality, mọi FK và quan hệ phụ thuộc.
2. Hoàn thiện **Physical Data Dictionary** cho tất cả Core tables: đầy đủ field, type, PK/FK, nullable, default, unique, check, index, mô tả.
3. Chốt danh sách status và giá trị CHECK đầy đủ cho từng bảng.
4. Rà soát toàn bộ FK và delete behavior.
5. Rà soát Index dựa trên các truy vấn/API.
6. Đối chiếu từng Functional Requirement/Use Case với entity và thao tác dữ liệu.
7. Chốt schema vật lý trước khi viết migration.

## 17.2. Kiểm tra môi trường Windows (chỉ kiểm tra, chưa cài)
- Xác minh Windows edition/version/build.
- Kiểm tra CPU virtualization đã bật.
- Kiểm tra/chuẩn bị điều kiện WSL2.
- Kiểm tra RAM và dung lượng đĩa.
- Kiểm tra port 5432 và 5050 có đang bị chiếm không.
- Chỉ sau khi người dùng đồng ý mới tiến hành cài Docker Desktop.

## 17.3. Triển khai sau khi người dùng xác nhận rõ
1. Cài Docker Desktop và kiểm tra Docker Engine/Compose.
2. Tạo `docker-compose.yml`, `.env.example`, `.gitignore`.
3. Khởi chạy PostgreSQL và pgAdmin.
4. Kiểm tra kết nối và volume persistence.
5. Tạo migrations theo thứ tự phụ thuộc.
6. Tạo schema/tables, PK/FK, constraints, indexes.
7. Tạo seeds.
8. Kiểm tra constraints và dữ liệu.
9. Kiểm thử các transaction nghiệp vụ.
10. Thử backup/restore.
11. Tích hợp Backend Node.js/Express/TypeScript.
12. Hướng dẫn các thành viên clone repo và khởi chạy cùng cấu hình.

**Không thực hiện các bước trên nếu chưa có xác nhận rõ của người dùng.**

---

# 18. Quy tắc làm việc dành cho AI tiếp tục dự án

1. Đóng vai trò Database Architect, Software Engineer và Technical Mentor.
2. Dùng DACN để hiểu nghiệp vụ; dùng Plan.md để tuân thủ quy trình.
3. Không tự ý thay đổi nghiệp vụ đã thống nhất.
4. Phân biệt rõ:
   - **Đã có trong tài liệu**
   - **Đã được người dùng xác nhận**
   - **Đề xuất kỹ thuật**
   - **Giả định/chưa xác nhận**
5. Nếu thiếu thông tin: nêu điểm thiếu, tác động, đề xuất và chờ xác nhận khi ảnh hưởng lớn.
6. Không tự mở rộng chức năng ngoài phạm vi.
7. Giải thích quyết định kỹ thuật bằng ví dụ thực tế của FlowFN.
8. Có thể gộp nhiều phần thiết kế liên quan để tăng tiến độ; không cần hỏi duyệt từng chi tiết nhỏ.
9. Với quyết định ảnh hưởng lớn hoặc nghiệp vụ chưa rõ, phải hỏi người dùng.
10. Khi người dùng đồng ý phương án khuyến nghị, áp dụng phương án mặc định đã đề xuất; không suy rộng thành cho phép viết SQL/cài đặt.
11. Không tạo SQL migration, không chạy Docker, không cài đặt hoặc thay đổi môi trường nếu chưa được xác nhận rõ.
12. Mỗi bước nên kết thúc bằng kết quả, quyết định đã chốt và điểm còn tồn đọng.
13. Khi thay đổi Entity/Field/Relationship/Business Rule, phải đánh giá ảnh hưởng đến ERD, Data Dictionary, Integrity, Index, Transaction, API và dữ liệu.
14. Không khẳng định đã triển khai hoặc kiểm thử nếu mới chỉ thiết kế trên giấy.

---

# 19. Prompt ngắn để mở đầu cuộc trò chuyện AI mới

Có thể sao chép nguyên phần dưới đây khi mở cuộc trò chuyện mới và đính kèm tài liệu này cùng DACN/Plan.md:

> Bạn đang tiếp tục dự án FlowFN. Hãy đọc toàn bộ file `FLOWFN_DATABASE_MASTER_CONTEXT.md` trước và xem đây là bản tổng hợp các quyết định Database đã được xác nhận đến 30/11/2026. Dùng `DACN_NHOM_64_13_11_v0.docx` làm nguồn nghiệp vụ gốc và `Plan.md` làm quy trình làm việc. Không tự ý thay đổi nghiệp vụ hoặc các quyết định đã chốt. Nếu có mâu thuẫn, thiếu thông tin hoặc cần thay đổi thiết kế, hãy nêu rõ tác động và đề xuất để tôi xác nhận. Trạng thái hiện tại: Database Blueprint logic đã thiết kế; chưa hoàn thiện Physical Data Dictionary và rà soát vật lý cuối cùng; chưa viết SQL migration, chưa cài Docker, chưa tạo DB/table và chưa thay đổi môi trường. Công nghệ đã chốt ở mức kiến trúc: PostgreSQL + Docker Desktop + Docker Compose + pgAdmin 4, làm việc nhóm shared. Hãy tiếp tục từ mục “Những việc còn lại – lộ trình tiếp theo”, không làm lại các quyết định đã chốt và không triển khai khi chưa được tôi cho phép.

---

## 20. Tuyên bố trạng thái cuối

**Database Blueprint của FlowFN đã hoàn thành ở mức thiết kế logic và đã được người dùng xác nhận các quyết định quan trọng.** Tuy nhiên, đây chưa phải schema vật lý sẵn sàng chạy production. Trước khi triển khai cần hoàn thiện Physical Data Dictionary, rà soát ERD/FK/cardinality/status và đối chiếu FR/UC. Mọi thao tác cài đặt, tạo database, tạo bảng, migration hoặc thay đổi môi trường đều cần sự xác nhận rõ ràng của người dùng.
