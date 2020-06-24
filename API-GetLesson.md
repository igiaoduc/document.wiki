API GetLesson: Lấy Danh sách các bài học

**Request Parameters**
|Parameter|Type|Description|Required|
|:-------|:-------|:-----|:-----|
|apikey|string|Khóa truy cập|Required|
|apisecret|string|Mã bí mật truy cập|Required|
|module|string| "elearning"|Required|
|action|string| "GetLesson"|Required|
|catid|int| ID chủ đề lấy ở API-GetCat|Optional|
|page|int| là số trang, bắt đầu bằng 1|Optional|
|per_page|int| số bản ghi trả về trên một lần gọi, tối đa là 100|Optional|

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
    "data": [
        {
            "did": 1,
            "catid": 1,
            "cid": 6,
            "sid": 46,
            "title": "\u00c2m nh\u1ea1c l\u1edbp 6 - Ti\u1ebft 14",
            "author_name": "V\u0169 Mai Lan",
            "author_school": "Tr\u01b0\u1eddng Chu V\u0103n An - S\u00f4 17, Th\u1ee5y Khu\u00ea, T\u00e2y H\u1ed3",
            "idprovince": 0,
            "iddistrict": 0
        },
        {
            "did": 2,
            "catid": 1,
            "cid": 7,
            "sid": 5,
            "title": "Luy\u1ec7n t\u1eadp h\u00ecnh h\u1ecdc - Ti\u1ebft 23, 24",
            "author_name": "\u0110\u1ed7 H\u1ea3i H\u00f2a",
            "author_school": "Tr\u01b0\u1eddng THCS V\u0103n Y\u00ean",
            "idprovince": 2,
            "iddistrict": 15
        },
        {
            "did": 3,
            "catid": 1,
            "cid": 7,
            "sid": 5,
            "title": "T\u00ednh ch\u1ea5t tia ph\u00e2n gi\u00e1c c\u1ee7a m\u1ed9t g\u00f3c",
            "author_name": "\u0110\u1ed7 H\u1ea3i H\u00f2a",
            "author_school": "Tr\u01b0\u1eddng THCS V\u0103n Y\u00ean",
            "idprovince": 2,
            "iddistrict": 15
        }
    ]
}
```

**Ghi chú các trường dữ liệu trả về trong mã JSON**
|Parameter|Type|Description|
|:-------|:-------|:-----|
|did|int|ID học liệu|
|catid|int|ID loại học liệu|
|cid|int|ID Lớp|
|sid|int|ID ID Môn học|
|title|string|Tên học liệu (Tiêu đề)|
|author_name|string|Giáo viên (tác giả)|
|author_school|string|Tên trường học của tác giả|
|idprovince|int|ID Tỉnh Thành|
|iddistrict|int|ID Quận Huyện|