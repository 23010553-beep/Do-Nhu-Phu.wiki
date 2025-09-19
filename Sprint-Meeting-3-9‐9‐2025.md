# **User story 5**
## **Routing in laravel**
### 1. Khái niệm Routing

* Routing là quá trình ánh xạ (mapping) các request từ client đến một đoạn code cụ thể trong ứng dụng.

* Laravel cung cấp hệ thống routing đơn giản nhưng mạnh mẽ, cho phép bạn định nghĩa ứng dụng sẽ phản hồi thế nào trước các request khác nhau.

### 2. Định nghĩa Route trong Laravel

* Để định nghĩa một route, Laravel cung cấp Route class với nhiều phương thức (GET, POST, PUT, DELETE...).

Ví dụ: định nghĩa route GET trả về “Hello World”:
```php
Route::get('/', function () {
    return 'Hello World';
});
```
### 3. Cấu trúc thư mục Route

* Các route trong Laravel được định nghĩa trong thư mục routes/.

* Hai file quan trọng:

> * **web.php**

> > * Chứa các route dành cho giao diện web.

> > * Tích hợp session state và CSRF protection.

> * **api.php**

> > * Chứa các route dành cho API, stateless (không có session).

> > * Có thể tích hợp thêm authentication và authorization cho API.

👉 Tóm lại:

* web.php → xử lý request từ trình duyệt.

* api.php → đóng vai trò data provider cho API.

### 4. Ví dụ định nghĩa Route
```php
// Trong web.php
Route::get('/user', function () {
    return 'User will be loaded';
});
```

* Khởi động server bằng Artisan CLI:
```php
php artisan serve
```

* Mặc định server chạy tại http://localhost:8000.

* Truy cập http://localhost:8000/user sẽ thấy dòng User will be loaded.

### 5. Trả về View trong Route

Laravel cho phép trả về View thay vì chỉ trả về chuỗi:
```php
Route::get('/user', function () {
    return view('user');
});
```

File view tương ứng nằm trong thư mục resources/views/ → user.blade.php.

Ví dụ user.blade.php:
```php
<!DOCTYPE html>
<html>
<head>
    <title>User Page</title>
</head>
<body>
    <h1>User is loaded</h1>
</body>
</html>
```

👉 Như vậy, route có thể:

* Trả về text.

* Trả về HTML thông qua Blade template.

* Hoặc trả về dữ liệu từ database