# coding-standards

## 1. QUY TẮC VIẾT CODE (CODING RULES)

# A. Quy tắc đặt tên (Naming conventions)

| Đối tượng | Rule | Example | Note |
|---|---|---|---|
| Biến (Variables) | camelCase | `userName`, `totalPrice` | Dùng cho biến cục bộ hoặc biến private/protected |
| Hằng số (Constants) | SCEAM_SNAKE_CASE | `MAX_RETRY_COUNT`, `API_BASE_URL` | Dùng cho các giá trị fixed không đổi |
| Class/Interface | PascalCase | `UserService`, `BaseController` | Viết hoa chữ cái đầu mỗi từ |
| Hàm/Method | camelCase (động từ) | `getUsers`, `getUser`,  | Sử dụng danh từ số ít, số nhiều để mô tả |
| File/Component | PascalCase hoặc kebab-case | `UserController.ts` hoặc `user-controller.ts` | PascalCase cho component và kebab-case cho các loại file khác, tuân thủ quy tắc đặt tên của nestjs với module, service, controller, ... |
| Database Table | snake_case | `users`, `order_items` | Ưu tiên singular/plural theo convention team |
| Database Column | snake_case | `created_at`, `is_active` | Không dùng dấu cách |

---

# B. Quy tắc cấu trúc & formatting
## Formatting

- Tất cả phải sử dụng `Prettier` để format code tự động và phải format trước khi commit
  
## Import

### Thứ tự import

1. Thư viện chuẩn/framework
2. Thư viện bên thứ 3
3. Import nội bộ dự án

Ví dụ:

```ts
import React from "react";

import axios from "axios";

import UserService from "@/services/UserService";
```

---

## Alias path

- Sử dụng alias `@/` cho absolute path

Ví dụ:

```ts
import Button from "@/components/Button";
```

---

## Gitignore

Tuyệt đối không commit:

```gitignore
node_modules/
*.log
.env
.vscode/
dist/
bin/
```

---

# C. Logic rule

## Tránh duplicate code

- Nếu logic bị lặp từ 2 lần trở lên thì nên cân nhắc refactor thành function/module dùng chung
- Không copy-paste code chỉ để sửa vài dòng nhỏ
---

## Tránh hardcode

- Không hardcode các giá trị business logic
Ví dụ:
```ts
if (status = 1) // 1 là cái chóa gì?
```
Thay vào đó: 
```ts
const STATUS_ACTIVE = 1;
```
- Ưu tiên dùng `enum` nếu có nhiều trạng thái
- Chỉ hardcode nếu giá trị mang tính kỹ thuật cố định và không phải là business rule
---

# D. Quy tắc comment
Quy tắc chung: 
- Comment giải thích tại sao có dòng code này và những logic hoặc nghiệp vụ phức tạp , không được dùng để chữa cháy cho code khó hiểu
- Với mỗi hàm hoặc component, comment tên tác giả và id task theo format: `<author> <#id-task> start ... <author> <#id-task> end`
- Đối với các function common, chỉ cần ghi id task
- Ví dụ

```ts
// DongNNP #101 start
function a {
  formatName(), 
  return b,
}
// DongNNP #101 end

// #101 #102 ...
function formatName {
}

```


## Không comment lại thứ mà code đã thể hiện
- Comment không được mô tả những gì có thể đọc được trực tiếp từ code
- Comment nên giải thích lý do nghiệp vụ/kỹ thuật

## Không dùng comment để che giấu code khó hiểu
- Nếu cần comment để giải thích code khó đọc, hãy cải thiện code trước
- Ưu tiên:
    - Đặt tên rõ nghĩa
    - Tách hàm nhỏ
    - Viết logic rõ ràng
- Thay vì comment quá nhiều

## Thêm comment khi fix bug
- Comment giải thích lý do fix + đã fix như thế nào 

## Comment phải luôn được cập nhật
- Khi sửa code phải kiểm tra comment liên quan và phải xóa những comment đã outmeta
- 
## Không được comment cợt nhả
---

## 2. QUY TẮC VIẾT SQL (SQL RULES)

# A. Quy tắc đặt tên và thiết kế (Naming and design conventions)
- Đặt tên: Viết thường, dùng dấu gạch dưới (`user_accounts`, `order_id`). Tên table nển sử dụng danh từ số nhiều để mô tả.
- Primary Key: Tên cột là `id`. Kiểu dữ liệu nên là `BIGINT` (để tránh tràn khi scale).
- Timestamp: Các table luôn có 2 cột là `created_at` và `updated_at`. Các table nếu cần audit user thì nên có cả 4 fields: `created_at`, `updated_at`, `created_by`, `updated_by`.
- Soft Delete: Nên sử dụng field `is_deleted`, không nên `DROP` hoàn toàn đối với các feat delete.

---

# B. Quy tắc viết câu query (SQL query rule)
## Quy tắc chung: 
- Tất cả query word phải viết thường, không được viết in hoa.
- Các câu query dài phải xuống dòng
- Các `alias` phải rõ nghĩa
- Luôn dùng các `parameterized query` để truyền biến, không được nối chuỗi
- Luôn phải có `WHERE` khi `UPDATE/DELETE`
  
## SELECT: 
- Không được sử dụng `SELECT *` để tránh giẩm performance
- Phải liệt kê các fields cụ thể khi cần `SELECT`
  
## WHERE

- Sử dụng `EXPLAIN` hoặc `EXPLAIN ANALYZE` để kiểm tra execution plan trước khi viết query phức tạp.
- Tránh dùng hàm xử lý trực tiếp trong mệnh đề `WHERE` nếu có thể làm mất khả năng sử dụng Index.
- Ưu tiên query có thể tận dụng Index.

### Thay vì

```sql
select *
from users
where lower(email) = 'test@test.com';
```

 Không sử dụng được Index trên cột email.

### Nên:

```sql
select *
from users
where email = 'test@test.com';
```

---

## JOIN

- Luôn sử dụng `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN` rõ ràng.
- Không sử dụng implicit join (`from a, b where ...`).
- Luôn có điều kiện on rõ ràng khi `JOIN`.
- Đặt `alias` ngắn gọn và dễ hiểu cho bảng.

### Thay vì:

```sql
select *
from users, orders
where users.id = orders.user_id;
```

### Nên:

```sql
select
    u.id,
    u.username,
    o.total_price
from users u
inner join orders o
    on o.user_id = u.id;
```

---

## INSERT / UPDATE

- Sử dụng `batch insert` thay vì chạy nhiều câu lệnh `insert` trong vòng lặp.
- Giảm số lần kết nối database và tăng performance.
- Luôn sử dụng transaction khi cập nhật nhiều bảng liên quan.

### Thay vì

```sql
insert into members (name, location) values ('dong', 'Viet Nam');

insert into members (name, location) values ('chuong', '36');

insert into members (name, location) values ('phuc', 'Campuchia');
```

### Thì nên

```sql
insert into members (name, location)
values
    ('dong', 'Viet Nam'),
    ('chuong', '36'),
    ('phuc', 'Campuchia');
```

---

## TRANSACTION

- Luôn wrap trong transaction khi thực hiện nhiều thao tác liên quan đến nhau.
- Đảm bảo tính toàn vẹn dữ liệu (Data Integrity).
- Tránh trường hợp update thành công một phần.

### Ví dụ

```sql
begin;

update accounts
set balance = balance - 100
where id = 1;

update accounts
set balance = balance + 100
where id = 2;

commit;
```

# 3.CHECKLIST COMMIT REQUEST GIT

Áp dụng cho các Pull Request (PR) / Merge Request (MR) trước khi đẩy lên branch `develop` / `main`.

---

## A. Trước khi Commit (Pre-commit)

- [ ] Phải sử dụng `Prettier` để format code (`npm run format`)
- [ ] Xóa hết tất cả các `console.log` trong source code
- [ ] Xóa hết tất cả các comment không cần thiết
- [ ] Code chạy không được bị lỗi compile
- [ ] Không có file `.env` hoặc secrets (`API Key`, `password`, ...) trong code mới sửa
- [ ] Phải kiểm tra các file tạm (`tmp`, `cache`) trong `.gitignore`

---

## B. Commit Message Format (Theo Conventional Commits)

### Cấu trúc

```txt
<type>(<scope>): <description>
```

### Thành phần

- `<type>`: Loại thay đổi.
- `<scope>`: Module bị ảnh hưởng. Ví dụ: `auth`, `database`, `ui`.
- `<description>`: Mô tả ngắn gọn.
  - Không viết hoa chữ cái đầu.
  - Không dùng dấu chấm cuối câu.

### Danh mục Type phổ biến

| Type       | Ý nghĩa |
|------------|----------|
| `feat`     | Thêm tính năng mới |
| `fix`      | Sửa lỗi bug |
| `refactor` | Tái cấu trúc code (không thay đổi logic) |
| `update`   | Sửa requirement , không phải bug cũng không phải new feat |
| `chore`    | Cập nhật build script, package version |
| `docs`     | Thay đổi tài liệu (`README`) |
| `style`    | Sửa format/code style, không ảnh hưởng logic |
| `perf`     | Cải thiện hiệu năng |

### Ví dụ

```txt
feat(auth): add login with Google
fix(cart): resolve total price calculation error
docs(readme): update installation guide
```

---

## C. Khi tạo Pull Request (Merge Request)
- [ ] Đặt tên branch rõ ràng, viết thường, theo format `<type>/<id-issue>/<name>/<id-task-short-description-screen>`, ví dụ: `feat/2/dongnnp/002-login-screen` (name phải theo format tên + họ đệm)
- [ ] Phải verify lại code trên local thật kỹ
- [ ] Mô tả PR rõ ràng (Mục đích, cách selftest)


















