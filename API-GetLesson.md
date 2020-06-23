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
|data|string|Array data|

**Example Response JSON**
```json

```