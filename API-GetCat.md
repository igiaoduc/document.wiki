**Request Parameters**
|Parameter|Type|Description|Required|
|:-------|:-------|:-----|:-----|
|apikey|string|Khóa truy cập|Required|
|apisecret|string|Mã bí mật truy cập|Required|
|module|string| "elearning"|Required|
|action|string| "GetCat"|Required|

**Response Parameters**
|Parameter|Type|Description|
|:-------|:-------|:-----|
|data|string|Array data|

**Example Response JSON**
```json
{
  "status": "success",
  "code": "0000",
  "message": "",
  "data": [
    {
      "id": 69,
      "parentid": 0,
      "title": "Bài giảng trên truyền hình",
      "alias": "Bai-giang-tren-truyen-hinh",
      "weight": 1,
      "status": 1
    },
    {
      "id": 1,
      "parentid": 0,
      "title": "Bài giảng eLearning",
      "alias": "Bai-giang-eLearning",
      "weight": 2,
      "status": 1
    },
    {
      "id": 64,
      "parentid": 60,
      "title": "Nghề truyền thống",
      "alias": "Nghe-truyen-thong",
      "weight": 8,
      "status": 1
    }
  ]
}
```