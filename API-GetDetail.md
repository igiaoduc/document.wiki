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
|sid|int|ID học liệu|
|title|string|Tên học liệu (Tiêu đề)|
|author_name|string|Giáo viên (tác giả)|
|author_school|string|Tên trường học của tác giả|
|idprovince|string|ID Tỉnh Thành|
|iddistrict|string|ID Quận Huyện|

(Các trường dữ liệu khác đang cập nhật)