API GetClass: Lấy Danh sách các Lớp học

**Request Parameters**
|Parameter|Type|Description|Required|
|:-------|:-------|:-----|:-----|
|apikey|string|Khóa truy cập|Required|
|apisecret|string|Mã bí mật truy cập|Required|
|module|string| "elearning"|Required|
|action|string| "GetClass"|Required|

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
   "status":"success",
   "code":"0000",
   "message":"",
   "data":[
      {
         "cid":22,
         "title":"Nh\u00e0 tr\u1ebb",
         "alias":"Nha-tre",
         "description":"",
         "weight":1
      },
      {
         "cid":23,
         "title":"L\u1edbp 3 Tu\u1ed5i",
         "alias":"Lop-3-Tuoi",
         "description":"",
         "weight":2
      },
      {
         "cid":24,
         "title":"L\u1edbp 4 Tu\u1ed5i",
         "alias":"Lop-4-Tuoi",
         "description":"",
         "weight":3
      },
      {
         "cid":25,
         "title":"L\u1edbp 5 Tu\u1ed5i",
         "alias":"Lop-5-Tuoi",
         "description":"",
         "weight":4
      },
      {
         "cid":1,
         "title":"L\u1edbp 1",
         "alias":"Lop-1",
         "description":"",
         "weight":5
      },
      {
         "cid":2,
         "title":"L\u1edbp 2",
         "alias":"Lop-2",
         "description":"",
         "weight":6
      },
      {
         "cid":3,
         "title":"L\u1edbp 3",
         "alias":"Lop-3",
         "description":"",
         "weight":7
      },
      {
         "cid":4,
         "title":"L\u1edbp 4",
         "alias":"Lop-4",
         "description":"",
         "weight":8
      },
      {
         "cid":5,
         "title":"L\u1edbp 5",
         "alias":"Lop-5",
         "description":"",
         "weight":9
      },
      {
         "cid":12,
         "title":"L\u1edbp 12",
         "alias":"Lop-12",
         "description":"",
         "weight":16
      }
   ]
}
```