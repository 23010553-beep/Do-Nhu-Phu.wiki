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

# **User story 6**
## **Controllers in laravel**
### 1. Khái niệm

* Controller và View là hai thành phần quan trọng trong ứng dụng Laravel.

* Controller: chịu trách nhiệm xử lý HTTP request và trả về response.

* View: chịu trách nhiệm hiển thị HTML đến người dùng.

👉 Controller thực hiện các tác vụ như: truy vấn dữ liệu từ database, kiểm tra/validate dữ liệu đầu vào.
👉 View chỉ tập trung vào việc hiển thị giao diện.

### 2. Một số mẹo khi dùng Controllers và Views

* Sử dụng Dependency Injection trong controller để code dễ test và tái sử dụng.

* Sử dụng View Composers để chia sẻ dữ liệu tới nhiều view.

* Dùng Blade Templates để tạo HTML động.

* Luôn viết tài liệu/comment cho controller và view để dễ bảo trì.

### 3. Controller trong Laravel

* Controllers thường là PHP class chứa các method xử lý request cụ thể.

* Ví dụ: một request GET đến /user có thể được xử lý bởi method getUser() trong UserController.

* Cú pháp tạo controller bằng Artisan CLI:
```php
php artisan make:controller UserController
```

* File controller được tạo trong:
app/Http/Controllers/.

### 4. Routing và Controller

* Trong bài học Routing, ta viết logic trực tiếp trong file web.php.

* Tuy nhiên, điều này làm route file trở nên “bẩn” (dirty).

* Để tách biệt, ta đưa logic vào Controller và chỉ gọi Controller từ route.

Ví dụ trong web.php:
```php
use App\Http\Controllers\UserController;

Route::get('/user/{id}', [UserController::class, 'getUser']);
```

Trong UserController.php:
```php
namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Models\User;

class UserController extends Controller
{
    public function getUser($id)
    {
        $user = User::find($id);

        return view('user.profile', ['user' => $user]);
    }
}
```

👉 Như vậy, route chỉ gọi đến controller, còn toàn bộ logic xử lý nằm trong controller.

### 5. Views trong Laravel

* Views được lưu trong thư mục: resources/views/.

* Views sử dụng Blade template engine (*.blade.php).

Ví dụ: file resources/views/user/profile.blade.php:
```php
<!DOCTYPE html>
<html>
<head>
    <title>User Profile</title>
</head>
<body>
    <h1>{{ $user->name }}</h1>
</body>
</html>
```
### 6. Migration và Seeder hỗ trợ Controllers

* Nếu query dữ liệu mà chưa có database, Laravel sẽ báo lỗi.

* Để tạo bảng mặc định:
```php
php artisan migrate
```

* Để thêm dữ liệu mẫu (dummy data) vào database:
```php
php artisan db:seed
```

* Seeder file nằm trong thư mục: database/seeders/.

### 7. Quy trình hoạt động

* Client gửi request đến URL /user/{id}.

* Route trong web.php ánh xạ request đến UserController@getUser.

* Controller xử lý: lấy user từ database theo ID.

* View profile.blade.php nhận dữ liệu từ Controller và render HTML.

* Kết quả trả về cho người dùng.