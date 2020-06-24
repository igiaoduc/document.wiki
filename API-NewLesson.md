API NewLesson: Đăng bài giảng mới	

**Request Parameters**
|Parameter|Type|Description|Required|
|:-------|:-------|:-----|:-----|
|apikey|string|Khóa truy cập|Required|
|apisecret|string|Mã bí mật truy cập|Required|
|module|string| "elearning"|Required|
|action|string| "NewLesson"|Required|
|catid|int|ID loại học liệu|Required|
|cid|int|ID Lớp|Required|
|sid|int|ID Môn học|Required|
|chapterid|int|ID Mảng kiến thức (Chương)|
|title|string|Tên học liệu (Tiêu đề)|Required|
|introtext|string|Tóm tắt học liệu|Required|
|fileimage|string|URL Hình minh họa|
|uploadtime|unixtimestamp|Thời gian đăng|
|updatetime|unixtimestamp|Thời gian cập nhật cuối|
|user_name|string|Mã Giáo viên (tác giả)|
|author_name|string|Tên Giáo viên|Required|
|author_school|string|Tên trường học của tác giả|
|idprovince|int|ID Tỉnh Thành|
|iddistrict|int|ID Quận Huyện|
|lid|int|ID Gấy phép 1: CC-BY; 2: CC-BY-SA; 3: Giấy phép Youtube|
|view_hits|int|Lượt xem|
|download_hits|int|Lượt tải về|
|comment_hits|int|Bình luận (comments về học liệu)|
|rating_detail|int|Kết quả đánh giá (voted)|
|linkdirect|string|File tải lên|Required|

**Response Parameters**
|Parameter|Type|Description|
|:-------|:-------|:-----|
|status|string|Nếu thành công thì là success, thất bại (có lỗi) thì là error|
|code|string|Mã lỗi nếu có|
|message|string|Thông tin lỗi nếu có|

**Example Response JSON**
```json
```

