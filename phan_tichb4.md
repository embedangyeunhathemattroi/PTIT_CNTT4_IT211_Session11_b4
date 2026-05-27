Dưới đây là bản trình bày **Markdown (MD)** đúng chuẩn để bạn nộp bài:

---

#  Phân tích tác động của các loại độ phủ mã nguồn (Code Coverage)

---

# 1. Vì sao Line Coverage cao (90%) nhưng vẫn có bug logic?

##  Bản chất vấn đề

**Line Coverage chỉ đo:**

> Bao nhiêu dòng code đã được chạy qua khi test

 Nhưng không đảm bảo:

* Logic đúng hay sai
* Các nhánh điều kiện đã được kiểm tra đầy đủ
* Các case lỗi đã được test

---

##  Nguyên nhân khiến vẫn có bug

###  1. Chỉ test “happy path”

Test chỉ đi theo luồng đúng, dữ liệu hợp lệ.

 Ví dụ:

* luôn nhập dữ liệu đúng
* không test lỗi / null / boundary

---

### 2. Không test đầy đủ nhánh if/else

Code:

```java
if (total > 1000) {
    discount = 0.1;
}
```

Test chỉ:

* total = 2000 → chạy if

 Không test:

* total = 500 → nhánh else (không chạy)

---

### 3. Code chạy ≠ đúng logic

Dòng code được chạy nhưng:

* kết quả có thể sai
* logic có thể thiếu case

---

###  4. Mock quá nhiều

* test không chạm logic thật
* chỉ verify hành vi giả lập

---

# 2. Line Coverage vs Branch Coverage

## Line Coverage

* Đo số dòng code được chạy
* Đơn giản nhưng thiếu chính xác logic

 Ví dụ:

* chạy qua dòng if là tính OK

---

##  Branch Coverage

* Đo số nhánh logic (true/false)
* Kiểm tra đầy đủ decision points

 Ví dụ:

* if phải test cả true và false

---

## So sánh

| Tiêu chí      | Line Coverage   | Branch Coverage   |
| ------------- | --------------- | ----------------- |
| Đo gì         | Dòng code       | Nhánh logic       |
| Mức độ        | Cơ bản          | Chính xác hơn     |
| Phát hiện bug | Thấp            | Cao               |
| Kiểm tra      | “có chạy không” | “đúng logic chưa” |

---

# 3. Vì sao Branch Coverage quan trọng hơn?

## Branch Coverage giúp:

* Phát hiện thiếu case logic
* Kiểm tra đầy đủ if/else
* Tránh bug ở edge case
* Giảm lỗi production

---

## Kết luận:

> Line Coverage cao không đảm bảo chất lượng
> Branch Coverage phản ánh đúng logic nghiệp vụ hơn

---

# 4. Ví dụ minh họa

---

##  Ví dụ 1: Discount logic

```java
public double calculateDiscount(double total) {
    if (total > 1000) {
        return total * 0.9;
    }
    return total;
}
```

---

###  Test hiện tại

```java
calculateDiscount(1500);
```

---

###  Kết quả

* Line Coverage: 100%
* Branch Coverage: 50% ❌

---

###  Thiếu gì?

Chưa test:

```java
total <= 1000
```

---

### Rủi ro

Nếu code bị lỗi:

```java
return total * 0;
```

 Test hiện tại không phát hiện bug
---

### Branch Coverage đúng

Phải test:

* total > 1000
* total <= 1000

---

# Ví dụ 2: Try-Catch logic

```java
public String getUserName(User user) {
    try {
        return user.getName();
    } catch (Exception e) {
        return "UNKNOWN";
    }
}
```

---

###  Test hiện tại

```java
User user = new User("An");
getUserName(user);
```

---

### Coverage

* Line Coverage: 100%
* Branch Coverage: thấp ❌

---

### Thiếu case

```java
user = null;
```

---

###  Bug tiềm ẩn

* NullPointerException xảy ra
* catch không được kiểm tra đúng

---

### ✔ Branch Coverage đúng cần test:

* user hợp lệ → try block
* user null → catch block

---

# KẾT LUẬN CHUNG

##  Line Coverage:

* Dễ đạt
* Không phản ánh logic
* Có thể “ảo”

##  Branch Coverage:

* Khó hơn
* Kiểm tra logic thật
* Quan trọng hơn trong thực tế

---

##  Insight quan trọng:
> “Code chạy qua chưa chắc đúng, nhưng branch được test thì logic mới được đảm bảo”

-