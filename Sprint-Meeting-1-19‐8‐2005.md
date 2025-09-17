# Sprint Meeting 1

## User Story 1

### PHP

#### Khái niệm PHP
- PHP là từ viết tắt của **PHP: Hypertext Preprocessor**.  
- PHP là ngôn ngữ kịch bản phía máy chủ, mã nguồn mở, được sử dụng rộng rãi trong phát triển web.  
- Các tập lệnh PHP được thực thi trên máy chủ và trả kết quả về trình duyệt.  
- PHP có thể tải xuống và sử dụng miễn phí.  

#### Cú pháp PHP
- Mã PHP được đặt trong cặp thẻ:  

```php
<?php
   // code
?>
Một file .php có thể chứa cả mã HTML và PHP.

Ví dụ:

php
Copy code
<!DOCTYPE html>
<html>
   <body>
      <h1>My first PHP page</h1>
      <?php
         echo "Hello World!";
      ?>
   </body>
</html>
Biến trong PHP bắt đầu bằng ký hiệu $, phân biệt chữ hoa và chữ thường.

Ví dụ:

php
Copy code
<?php
   $x = 5;
   $y = "Hello";
   echo $x;
   echo $y;
?>
Cấu trúc điều khiển
PHP hỗ trợ các cấu trúc điều khiển:

Rẽ nhánh: if, else, elseif, switch.

Vòng lặp: for, while, do...while, foreach.

Ví dụ vòng lặp:

php
Copy code
<?php
   for ($i = 1; $i <= 5; $i++) {
      echo "Số: $i <br>";
   }
?>
Hàm
Hàm được khai báo bằng từ khóa function.

Có thể truyền tham số và giá trị trả về.

Ví dụ:

php
Copy code
<?php
   function tong($a, $b) {
      return $a + $b;
   }
   echo tong(5, 3); // Kết quả: 8
?>
Vai trò của PHP trong phát triển ứng dụng web
Xử lý logic phía backend: session, cookie, form.

Kết nối và thao tác với cơ sở dữ liệu (MySQL, PostgreSQL...).

Bảo mật: chống SQL Injection, XSS, CSRF.

Làm nền tảng cho các framework mạnh mẽ như Laravel.

User Story 2
Laravel
Giới thiệu về Laravel
Laravel là framework PHP phổ biến, sử dụng mô hình MVC (Model – View – Controller).

Giúp xây dựng ứng dụng web nhanh chóng, có tổ chức và dễ bảo trì.

Các tính năng nổi bật
Routing đơn giản.

Blade Template Engine để quản lý giao diện.

Eloquent ORM thao tác cơ sở dữ liệu thuận tiện.

Migration & Seeder để quản lý bảng.

Middleware & Authentication để bảo mật.

Lợi ích của Laravel
Tiết kiệm thời gian phát triển nhờ nhiều chức năng sẵn có.

Cộng đồng lớn, tài liệu phong phú.

Dễ dàng mở rộng và bảo trì.