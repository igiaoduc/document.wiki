API GetSubjects:	Lấy Danh sách các Môn học

**Request Parameters**
|Parameter|Type|Description|Required|
|:-------|:-------|:-----|:-----|
|apikey|string|Khóa truy cập|Required|
|apisecret|string|Mã bí mật truy cập|Required|
|module|string| "elearning"|Required|
|action|string| "GetSubjects"|Required|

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
            "sid": 11,
            "title": "\u00c2m nh\u1ea1c",
            "alias": "Am-nhac",
            "image": "\/elearning\/images\/am-nhac.jpg",
            "description": "",
            "weight": 1
        },
        {
            "sid": 46,
            "title": "\u00c2m nh\u1ea1c v\u00e0 M\u0129 thu\u1eadt",
            "alias": "Am-nhac-va-Mi-thuat",
            "image": "",
            "description": "",
            "weight": 2
        },
        {
            "sid": 10,
            "title": "C\u00f4ng ngh\u1ec7",
            "alias": "Cong-nghe",
            "image": "",
            "description": "",
            "weight": 3
        },
        {
            "sid": 32,
            "title": "\u0110\u1ea1i s\u1ed1",
            "alias": "Dai-so",
            "image": "",
            "description": "",
            "weight": 4
        },
        {
            "sid": 42,
            "title": "\u0110\u1ea1i s\u1ed1 v\u00e0 gi\u1ea3i t\u00edch",
            "alias": "Dai-so-va-giai-tich",
            "image": "",
            "description": "",
            "weight": 5
        },
        {
            "sid": 31,
            "title": "Gi\u00e1o d\u1ee5c qu\u1ed1c ph\u00f2ng - an ninh",
            "alias": "Giao-duc-quoc-phong-an-ninh",
            "image": "",
            "description": "",
            "weight": 30
        }
    ]
}
```