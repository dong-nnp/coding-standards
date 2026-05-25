# coding-standards

## 1. QUY TẮC VIẾT CODE (CODING RULES)

# A. Quy tắc đặt tên (Naming Conventions)

| Đối tượng | Rule | Example | Note |
|---|---|---|---|
| Biến (Variables) | camelCase | `userName`, `totalPrice` | Dùng cho biến cục bộ hoặc biến private/protected |
| Hằng số (Constants) | UPPER_SNAKE_CASE | `MAX_RETRY_COUNT`, `API_BASE_URL` | Dùng cho các giá trị fixed không đổi |
| Class/Interface | PascalCase | `UserService`, `BaseController` | Viết hoa chữ cái đầu mỗi từ |
| Hàm/Method | camelCase (động từ) | `getUserInfo()`, `calculateTotal()` | Tên hàm nên mô tả hành động |
| File/Component | PascalCase hoặc kebab-case | `UserController.ts` hoặc `user-controller.ts` | Tùy theo công nghệ |
| Database Table | snake_case | `users`, `order_items` | Ưu tiên singular/plural theo convention team |
| Database Column | snake_case | `created_at`, `is_active` | Không dùng dấu cách |

---

# B. Quy tắc cấu trúc & formatting
## Formatting

- Tất cả phải sử dụng Prettier để format code tự động và phải format trước khi commit
  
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

## Alias Path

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

# C. Logic Rule

## Tránh Duplicate Code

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
- Ưu tiên dùng Enum nếu có nhiều trạng thái
- Chỉ hardcode nếu giá trị mang tính kỹ thuật cố định và không phải là business rule
---

# D. Quy tắc Comment
Quy tắc chung: Comment giải thích tại sao có dòng code này và những logic hoặc nghiệp vụ phức tạp , không được dùng để chữa cháy cho code khó hiểu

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

## KHÔNG ĐƯỢC COMMENT CỢT NHẢ

## 2. QUY TẮC VIẾT SQL (SQL RULES)

# A. Quy tắc đặt tên và thiết kế (Naming and design conventions)








