API NewLesson: Đăng bài giảng mới	

**Request Parameters**
|Parameter|Type|Description|Required|
|:-------|:-------|:-----|:-----|
|apikey|Single Line|Khóa truy cập|Required|
|apisecret|Single Line|Mã bí mật truy cập|Required|
|module|Single Line| "elearning"|Required|
|action|Single Line| "NewLesson"|Required|
|cat_id|Lookup|ID chủ đề|Required|
|class_id|Lookup|ID Lớp|Required depend on cat type|
|subject_id|Lookup|ID Môn học|Required depend on cat type|
|chapter_id|Lookup|ID Mảng kiến thức (Chương)|
|title|Single Line|Tên học liệu (Tiêu đề)|Required|
|introtext|Multi Line|Tóm tắt học liệu|Required|
|description|Rich Text|Nội dung học liệu|
|fileimage|URL|URL Hình minh họa|
|license_id|Lookup|ID Gấy phép 1: CC-BY; 2: CC-BY-SA; 3: Giấy phép Youtube|
|type_id|Lookup|ID Loại học liệu|
|author_name|Single Line|Tên Giáo viên|Required|
|author_school|Single Line|Tên trường học của tác giả|
|author_email|Email|Email cá nhân của tác giả|
|author_phone|Single Line|Số máy bàn của tác giả|
|author_mobile|Single Line|Số di động của tác giả|
|author_add|Single Line|Địa chỉ của tác giả|
|province_id|Lookup|ID Tỉnh Thành|Required|
|district_id|Lookup|ID Quận Huyện|
|linkdirect|URL or Array URL|File tải lên|Required|

**Response Parameters**
|Parameter|Type|Description|
|:-------|:-------|:-----|
|status|string|Nếu thành công thì là success, thất bại (có lỗi) thì là error|
|code|string|Mã lỗi nếu có|
|message|string|Thông tin lỗi nếu có|

**Example Response JSON**
```json
```

