API GetDetail: Lấy nội dung chi tiết bài giảng	

**Request Parameters**
|Parameter|Type|Description|Required|
|:-------|:-------|:-----|:-----|
|apikey|string|Khóa truy cập|Required|
|apisecret|string|Mã bí mật truy cập|Required|
|module|string| "elearning"|Required|
|action|string| "GetLesson"|Required|
|did|int| ID học liệu|Required|

**Response Parameters**
|Parameter|Type|Description|
|:-------|:-------|:-----|
|data|string|JSON data|

**Example Response JSON**
```json
{
    "status": "success",
    "code": "0000",
    "message": "",
    "data": [
        {
            "did": 7412,
            "catid": 69,
            "cid": 12,
            "sid": 9,
            "title": "B\u00ecnh \u0111\u1eb3ng trong h\u00f4n nh\u00e2n v\u00e0 gia \u0111\u00ecnh, lao \u0111\u1ed9ng",
            "author_name": "Cao Th\u1ecb T\u00ecnh",
            "author_school": "Tr\u01b0\u1eddng THPT 19-5 Kim B\u00f4i",
            "idprovince": 305,
            "iddistrict": 0
        }
    ]
}
```

**Ghi chú các trường dữ liệu trả về trong mã JSON**
|Parameter|Type|Description|
|:-------|:-------|:-----|
|catid|int|ID loại học liệu|
|cid|int|ID Lớp|
|sid|int|ID Môn học|
|title|string|Tên học liệu (Tiêu đề)|
|introtext|string|Tóm tắt học liệu|
|fileimage|string|URL Hình minh họa|
|uploadtime|unixtimestamp|Thời gian đăng|
|updatetime|unixtimestamp|Thời gian cập nhật cuối|
|user_name|string|Mã Giáo viên (tác giả)|
|author_name|string|Tên Giáo viên|
|author_school|string|Tên trường học của tác giả|
|idprovince|int|ID Tỉnh Thành|
|iddistrict|int|ID Quận Huyện|
|lid|int|ID Gấy phép|
|view_hits|int|Lượt xem|
|download_hits|int|Lượt tải về|
|comment_hits|int|Bình luận (comments về học liệu)|
|rating_detail|int|Kết quả đánh giá (voted)|

(Các trường dữ liệu khác đang cập nhật)