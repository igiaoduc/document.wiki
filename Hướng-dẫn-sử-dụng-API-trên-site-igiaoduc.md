Để đăng dữ liệu vào website igiaoduc.vn có thể thực hiện qua API, Bạn cần liên hệ quản trị hệ thống igiaoduc để được cấp apikey và apisecret, chi tiết các thông tin cần có:
1. Tên website
2. Domain website chính
3. Địa chỉ API của website
4. IP máy chủ gọi API igiaoduc
5. Thông tin lập trình viên để test API

# Hướng dẫn sử dụng API trên site igiaoduc

Thực hiện lệnh POST vào URL https://api.igiaoduc.vn/api.php với đầu vào được mô tả bên dưới, dữ liệu trả về dạng JSON, sử dụng hàm `json_decode` để chuyển thành array và thao tác.

Các tham số bắt buộc

```
[
    'apikey' => '...', // Khóa được cung cấp
    'apisecret' => '...', // Mã bí mật được cung cấp
    'action' => 'GetLesson', // Tên API được list bên dưới
    'module' => 'elearning', // Module xử lý, ở đây là elearning, để trống thì là API của hệ thống
]
```

Các tham số tùy chọn tùy theo từng API cụ thể quy định. Dữ liệu trả về cố định (toàn bộ các API đều sẽ có) như sau

```
[
    'status' => 'success', // Nếu thành công thì là success, thất bại (có lỗi) thì là error
    'code' => '0000', // Mã lỗi nếu có
    'message' => '' // Thông tin lỗi nếu có
]
```

Ví dụ code hoàn chỉnh gọi API từ một site PHP khác.

```php

$api_remote_url = 'https://api.igiaoduc.vn/api.php';
$agent = 'NukeViet Remote API Lib';

$site_timezone = 'Asia/Ho_Chi_Minh';
date_default_timezone_set($site_timezone);

$ch = curl_init();

curl_setopt($ch, CURLOPT_URL, $api_remote_url);
curl_setopt($ch, CURLOPT_HEADER, 0);

$safe_mode = (ini_get('safe_mode') == '1' || strtolower(ini_get('safe_mode')) == 'on') ? 1 : 0;
$open_basedir = ini_get('open_basedir') ? true : false;
if (!$safe_mode and !$open_basedir) {
    curl_setopt($ch, CURLOPT_FOLLOWLOCATION, 1);
    curl_setopt($ch, CURLOPT_MAXREDIRS, 10);
}

$request = [
    // Tham số bắt buộc
    'apikey' => '...',
    'apisecret' => '...',
    'action' => 'GetLesson',
    'module' => 'elearning'
];

curl_setopt($ch, CURLOPT_TIMEOUT, 20);
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
curl_setopt($ch, CURLOPT_USERAGENT, $agent);

curl_setopt($ch, CURLOPT_POST, sizeof($request));
curl_setopt($ch, CURLOPT_POSTFIELDS, $request);

$res = curl_exec($ch);

curl_close($ch);

$responsive = json_decode($res, true);

echo "<pre><code>";
print_r($responsive);
echo "</code></pre>";
```

Danh sách các API, cách sử dụng xem tại trang liệt kê bên phải.