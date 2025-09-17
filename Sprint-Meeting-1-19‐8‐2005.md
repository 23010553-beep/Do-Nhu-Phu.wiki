# **Sprint Meeting 1: User Story 1**
## **User story 1**
###  **Nội dung:**
1.  Giới thiệu PHP

2.  Cú pháp PHP

3.  Cấu trúc điều khiển

4.  Hàm

5.  Vai trò của PHP trong phát triển ứng dụng web
### 1. Giới thiệu PHP
**1.1 Định nghĩa:**

* PHP (Hypertext Preprocessor) là một ngôn ngữ kịch bản mã nguồn mở, chủ yếu dùng cho phát triển web động.

* PHP cho phép viết mã phía server-side, giúp xây dựng các ứng dụng web linh hoạt, dễ dàng hiển thị và xử lý nội dung.

* PHP được tạo ra năm 1994 bởi Rasmus Lerdorf – một lập trình viên người Đan Mạch – Canada.

**1.2 Các đặc điểm nổi bật của PHP:**

* Phổ biến rộng rãi: PHP chiếm gần 40% thị phần trong phát triển website toàn cầu.

* Ứng dụng thực tế lớn: Facebook khởi đầu bằng PHP, hiện nay vẫn được nhiều “ông lớn” như Yahoo, Wikipedia và nhiều trang web khác sử dụng.

* Dễ học, dễ tiếp cận: Cú pháp đơn giản, gần gũi với các ngôn ngữ lập trình khác.

* Cộng đồng mạnh mẽ: Hệ sinh thái thư viện phong phú, nhiều tài nguyên học tập và cộng đồng hỗ trợ đông đảo.

* Khả năng mở rộng: Hỗ trợ phát triển ứng dụng web từ nhỏ đến lớn, thích hợp cả cho full-stack (xử lý logic phía server và tích hợp với giao diện web).
### 2. Cú pháp PHP

**2.1 Thẻ PHP**

* Mọi chương trình PHP đều bắt đầu và kết thúc bằng thẻ PHP:

```php
<?php
    // Mã PHP
?>
```
* Thẻ này giúp máy chủ web nhận biết đoạn mã nào cần được xử lý bằng PHP.

Ví dụ:
```php
<?php
    phpinfo(); // Hàm in ra thông tin về PHP và cấu hình server
?>
```

Khi chạy chương trình trên server (ví dụ localhost:8080), bạn sẽ thấy thông tin về phiên bản PHP được cài đặt.

**2.2 Lệnh echo và dấu chấm phẩy**

* Để in nội dung ra màn hình, ta sử dụng lệnh echo.

* Mỗi câu lệnh trong PHP phải kết thúc bằng dấu chấm phẩy ( ; ).

Ví dụ:
```php
<?php
    echo "Great things are under construction.";
?>
```
**2.3 Comment (Chú thích)**

* Comment giúp người lập trình giải thích code cho bản thân hoặc cho người khác.

* Comment không ảnh hưởng đến kết quả chạy chương trình.

* Có 2 loại comment trong PHP:

* Comment một dòng: dùng //
```php
<?php
    // Dòng này sẽ in ra một câu trên trang web
    echo "Xin chào!";
?>
```

* Comment nhiều dòng: dùng /* ... */
```php
<?php
    /* Đây là comment nhiều dòng
       Bạn có thể viết nhiều chú thích ở đây
       để giải thích chức năng của đoạn code */
    echo "Welcome to PHP!";
?>
```
**2.4 Biến trong PHP**

* Biến trong PHP được khai báo với ký hiệu $ đứng trước tên biến.

* Giá trị của biến có thể thay đổi trong quá trình thực thi chương trình.

Ví dụ:
```php
<?php
    $message = "Great things are under construction.";
    echo $message; // In ra: Great things are under construction.

    $message = "The great work has just started.";
    echo $message; // In ra: The great work has just started.
?>
```
### 3. Cấu trúc điều khiển trong PHP

Cấu trúc điều khiển cho phép bạn quyết định hoặc lặp lại việc thực thi đoạn code.

**3.1. Câu lệnh điều kiện if – else if – else**

Dùng để kiểm tra điều kiện và quyết định đoạn code nào sẽ chạy.

Ví dụ:
```php
<?php
$number = 42;

if ($number > 50) {
    echo "Number is greater than 50";
} elseif ($number < 50) {
    echo "Number is less than 50";
} else {
    echo "Number is 50";
}
?>
```

👉 Nếu $number = 42 → in ra: Number is less than 50
👉 Nếu $number = 100 → in ra: Number is greater than 50
👉 Nếu $number = 50 → in ra: Number is 50

**3.2. Vòng lặp for**

Chạy một đoạn code lặp lại nhiều lần dựa trên giá trị biến đếm.

Ví dụ:
```php
<?php
for ($i = 0; $i < 5; $i++) {
    echo "Iteration: $i <br>";
}
?>
```

👉 Kết quả in ra:

Iteration: 0
Iteration: 1
Iteration: 2
Iteration: 3
Iteration: 4

**3.3. Vòng lặp while**

Chạy khi điều kiện còn đúng.

Ví dụ:
```php
<?php
$i = 0;
while ($i < 5) {
    echo "While loop iteration: $i <br>";
    $i++;
}
?>
```
**3.4. Vòng lặp foreach (hay dùng với mảng)**

Dùng để duyệt qua từng phần tử của mảng.

Ví dụ:
```php
<?php
$numbers = [10, 20, 30, 40, 50];

foreach ($numbers as $num) {
    echo "Number is: $num <br>";
}
?>
```

👉 Kết quả: in lần lượt 10, 20, 30, 40, 50.

### 4. Hàm trong PHP

Hàm là một khối mã có thể tái sử dụng nhiều lần, giúp code gọn hơn và dễ bảo trì.

**4.1. Khai báo hàm**

Cú pháp:
```php
function functionName($thamSo1, $thamSo2, ...) {
    // code xử lý
    return $giatri; // (có thể có hoặc không)
}
```

**4.2. Ví dụ 1 – Hàm chào tên**
```php
<?php
function greet($name) {
    echo "Hello, $name <br>";
}

greet("PHP");
greet("Board Infinity");
?>
```

👉 Kết quả:

Hello, PHP
Hello, Board Infinity

**4.3. Ví dụ 2 – Hàm tính tổng**
```php
<?php
function addNumbers($a, $b) {
    return $a + $b;
}

$result = addNumbers(5, 10);
echo "The sum is: $result";
?>
```

👉 Kết quả: The sum is: 15
### 5. Vai trò của PHP trong phát triển ứng dụng web
**5.1. PHP trong lập trình phía server**

* PHP chủ yếu được dùng cho server-side scripting.

* Code PHP chạy trên máy chủ web, sau đó trả về HTML đến trình duyệt của người dùng.

* Điều này giúp tạo ra các trang web động và ứng dụng web.

**5.2. Độ phổ biến và tính linh hoạt**

* PHP là một trong những ngôn ngữ scripting phổ biến nhất thế giới.

* Được sử dụng từ các website cá nhân nhỏ cho đến các nền tảng lớn.

**5.3. Tích hợp cơ sở dữ liệu**

* PHP tích hợp dễ dàng với nhiều loại CSDL:

* MySQL, PostgreSQL, SQLite (quan hệ)

* Hỗ trợ cả NoSQL (như MongoDB).

* Nhờ đó, lập trình viên dễ dàng xây dựng ứng dụng web hướng dữ liệu (data-driven applications).

**5.4. Kết luận**

* PHP đóng vai trò xương sống trong phát triển ứng dụng web.

* Giúp hiện thực hóa từ trang web nhỏ đến hệ thống lớn.

* Tích hợp mạnh mẽ với CSDL và framework → nâng cao hiệu quả và tốc độ phát triển phần mềm.
## User story 2
### Giới thiệu về Laravel
### 1. Laravel là gì?

* Laravel là một framework PHP mã nguồn mở, do Taylor Otwell phát triển.

* Được thiết kế để xây dựng ứng dụng web theo mô hình MVC (Model – View – Controller).

* Dựa trên Symfony framework, giúp việc phát triển MVC trong PHP trở nên dễ dàng hơn.

* Hướng đến developer-friendly: cú pháp rõ ràng, dễ đọc, tài liệu chi tiết, hỗ trợ triển khai và bảo trì ứng dụng.

### 2. Các tính năng nổi bật của Laravel

* Kiến trúc MVC

> Tách riêng dữ liệu (Model), giao diện (View) và xử lý logic (Controller).

> Giúp code có tổ chức, dễ bảo trì, tái sử dụng.

* Eloquent ORM

> Cung cấp Object Relational Mapping (ORM).

> Cho phép làm việc với cơ sở dữ liệu thông qua các class/model thay vì viết SQL trực tiếp.

* Blade Templating Engine

> Template engine mạnh mẽ và dễ dùng.

> Hỗ trợ viết giao diện động với cú pháp đơn giản, gọn gàng.

* Authentication & Authorization

> Tích hợp sẵn hệ thống đăng nhập/xác thực và phân quyền người dùng.

> Hỗ trợ mã hóa mật khẩu, chống XSS, chống SQL Injection.

* Artisan CLI

> Công cụ dòng lệnh mạnh mẽ để:

>* Tạo code tự động (model, controller, migration, …).

>* Quản lý, chạy lệnh và bảo trì ứng dụng.

### 3. Ưu điểm của Laravel

* Dễ học, dễ dùng → phù hợp cho cả người mới bắt đầu.

* Cộng đồng lớn, hỗ trợ mạnh mẽ.

* Kho packages phong phú, dễ dàng mở rộng.

* Hiệu năng và khả năng mở rộng cao → xử lý lượng lớn người dùng.

* Bảo mật tốt với nhiều tính năng tích hợp sẵn.