# User story 8
## Database in laravel
### 1. Eloquent ORM

* Eloquent ORM là công cụ giúp bạn làm việc với cơ sở dữ liệu theo kiểu object-oriented.

* Mỗi bảng trong database sẽ tương ứng với một Model class trong Laravel.

* Model cho phép bạn truy vấn, thêm, sửa, xóa dữ liệu mà không cần viết SQL thủ công.

Ví dụ: Model User tương ứng với bảng users.
```php
// Lấy tất cả users
$users = User::all();

// Tìm user theo ID
$user = User::find(1);

// Tạo user mới
$user = new User();
$user->name = "John";
$user->email = "john@example.com";
$user->save();
```
### 2. Các thuộc tính trong Model

* $fillable: cho phép chỉ định cột nào có thể gán giá trị hàng loạt.

* $hidden: ẩn đi các cột khi dữ liệu được trả về (ví dụ: mật khẩu).

Ví dụ trong User model:
```php
class User extends Authenticatable
{
    protected $fillable = ['name', 'email', 'password'];
    protected $hidden = ['password', 'remember_token'];
}
```

👉 Điều này giúp quản lý dữ liệu rõ ràng và bảo mật hơn.
# User story 9
## Migrations in laravel
### 1. Khái niệm

* Migrations là “version control” cho cơ sở dữ liệu.

* Giúp bạn định nghĩa cấu trúc bảng (schema) bằng PHP thay vì SQL.

* Mỗi file migration gồm 2 method:

> * up() → định nghĩa thay đổi (tạo bảng, thêm cột, …).

> * down() → hoàn tác thay đổi (xóa bảng, rollback).

### 2. Tạo Migration

* Dùng Artisan command:
```php
php artisan make:migration create_users_table
```

* File migration được tạo trong thư mục database/migrations/.

Ví dụ migration tạo bảng users:
```php
public function up()
{
    Schema::create('users', function (Blueprint $table) {
        $table->id();
        $table->string('name');
        $table->string('email')->unique();
        $table->timestamp('email_verified_at')->nullable();
        $table->string('password');
        $table->timestamps();
    });
}

public function down()
{
    Schema::dropIfExists('users');
}
```
### 3. Chạy Migration

* Chạy toàn bộ migration:
```php
php artisan migrate
```

* Quay lui (rollback) migration cuối cùng:
```php
php artisan migrate:rollback
```
### 4. Seeder & Factory

* Seeder: dùng để nạp dữ liệu mẫu vào database.

* Factory: tạo dữ liệu giả (fake data) để test.

Ví dụ: Seeder tạo 10 users ngẫu nhiên:
```php
User::factory()->count(10)->create();
```
