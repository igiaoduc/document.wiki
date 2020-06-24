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
|status|string|Nếu thành công thì là success, thất bại (có lỗi) thì là error|
|code|string|Mã lỗi nếu có|
|message|string|Thông tin lỗi nếu có|
|data|string|JSON data|

**Example Response JSON**
```json
{
    "status": "success",
    "code": "0000",
    "message": "",
    "data": {
        "catid": 69,
        "cid": 12,
        "sid": 9,
        "title": "B\u00ecnh \u0111\u1eb3ng trong h\u00f4n nh\u00e2n v\u00e0 gia \u0111\u00ecnh, lao \u0111\u1ed9ng",
        "uploadtime": 1587254400,
        "updatetime": 1587254400,
        "user_name": "HBTV",
        "author_name": "Cao Th\u1ecb T\u00ecnh",
        "author_school": "Tr\u01b0\u1eddng THPT 19-5 Kim B\u00f4i",
        "idprovince": 305,
        "iddistrict": 0,
        "lid": 3,
        "view_hits": 3119,
        "download_hits": 0,
        "comment_hits": 0,
        "rating_detail": "12|4",
        "linkdirect": {
            "hoabinhtv.vn": [
                "http:\/\/hoabinhtv.vn\/chuong-trinh-lop-12\/giao-duc-cong-dan-lop-12-so-5-1942020"
            ]
        },
        "url": "https:\/\/igiaoduc.vn\/elearning\/binh-dang-trong-hon-nhan-va-gia-dinh-lao-dong-v1-l7412.html",
        "introtext": "",
        "fileimage": "https:\/\/igiaoduc.vn\/uploads\/\/elearning\/images\/monhoc\/giao-duc-cong-dan\/giao-duc-cong-dan-12.png"
    }
}
```

**Ghi chú các trường dữ liệu trả về trong mã JSON**
|Parameter|Type|Description|
|:-------|:-------|:-----|
|catid|int|ID loại học liệu|
|cid|int|ID Lớp|
|sid|int|ID Môn học|
|chapterid|int|ID Mảng kiến thức (Chương)|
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
|lid|int|ID Gấy phép 1: CC-BY; 2: CC-BY-SA; 3: Giấy phép Youtube|
|view_hits|int|Lượt xem|
|download_hits|int|Lượt tải về|
|comment_hits|int|Bình luận (comments về học liệu)|
|rating_detail|int|Kết quả đánh giá (voted)|
|linkdirect|string|File tải lên|
