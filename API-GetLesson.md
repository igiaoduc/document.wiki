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
{
    "status": "success",
    "code": "0000",
    "message": "",
    "data": [
        {
            "id": 1,
            "catid": 1,
            "cid": 6,
            "sid": 46,
            "title": "\u00c2m nh\u1ea1c l\u1edbp 6 - Ti\u1ebft 14",
            "alias": "Am-nhac-lop-6-Tiet-14",
            "author_name": "V\u0169 Mai Lan",
            "author_school": "Tr\u01b0\u1eddng Chu V\u0103n An - S\u00f4 17, Th\u1ee5y Khu\u00ea, T\u00e2y H\u1ed3",
            "idprovince": 0,
            "iddistrict": 0,
            "idward": 0,
            "fileimage": "",
            "introtext": "B\u00e0i gi\u1ea3ng ti\u1ebft 14, m\u00f4n \u00e2m nh\u1ea1c l\u1edbp 6"
        },
        {
            "id": 2,
            "catid": 1,
            "cid": 7,
            "sid": 5,
            "title": "Luy\u1ec7n t\u1eadp h\u00ecnh h\u1ecdc - Ti\u1ebft 23, 24",
            "alias": "Luyen-tap-hinh-hoc-Tiet-23-24",
            "author_name": "\u0110\u1ed7 H\u1ea3i H\u00f2a",
            "author_school": "Tr\u01b0\u1eddng THCS V\u0103n Y\u00ean",
            "idprovince": 2,
            "iddistrict": 15,
            "idward": 0,
            "fileimage": "",
            "introtext": "Luy\u1ec7t t\u00e2p h\u00ecnh h\u1ecdc l\u1edbp 7, Ti\u1ebft 23 v\u00e0 24"
        },
        {
            "id": 3,
            "catid": 1,
            "cid": 7,
            "sid": 5,
            "title": "T\u00ednh ch\u1ea5t tia ph\u00e2n gi\u00e1c c\u1ee7a m\u1ed9t g\u00f3c",
            "alias": "Tinh-chat-tia-phan-giac-cua-mot-goc",
            "author_name": "\u0110\u1ed7 H\u1ea3i H\u00f2a",
            "author_school": "Tr\u01b0\u1eddng THCS V\u0103n Y\u00ean",
            "idprovince": 2,
            "iddistrict": 15,
            "idward": 0,
            "fileimage": "",
            "introtext": "B\u00e0i gi\u1ea3ng m\u00f4n h\u00ecnh h\u1ecdc l\u1edbp 7 -  Ti\u1ebft 55: T\u00ednh ch\u1ea5t tia ph\u00e2n gi\u00e1c c\u1ee7a m\u1ed9t g\u00f3c"
        },
        {
            "id": 4,
            "catid": 1,
            "cid": 6,
            "sid": 9,
            "title": "Bi\u1ebft \u01a1n",
            "alias": "Biet-on",
            "author_name": "Ph\u1ea1m Th\u00e0nh Minh",
            "author_school": "Tr\u01b0\u1eddng THCS \u0110\u00ecnh T\u1ed5",
            "idprovince": 8,
            "iddistrict": 341,
            "idward": 0,
            "fileimage": "",
            "introtext": "Ti\u1ebft 6: B\u00e0i Bi\u1ebft \u01a1n - M\u00f4n Gi\u00e1o d\u1ee5c c\u00f4ng d\u00e2n l\u1edbp 6"
        },
        {
            "id": 5,
            "catid": 1,
            "cid": 6,
            "sid": 9,
            "title": "Th\u1ef1c hi\u1ec7n tr\u1eadt t\u1ef1 an to\u00e0n giao th\u00f4ng",
            "alias": "Thuc-hien-trat-tu-an-toan-giao-thong",
            "author_name": "Tr\u1ea7n Th\u1ecb Thanh Nga",
            "author_school": "Tr\u01b0\u1eddng THCS \u0110\u1ed1c T\u00edn",
            "idprovince": 2,
            "iddistrict": 16,
            "idward": 0,
            "fileimage": "",
            "introtext": "Ti\u1ebft 23, 24: Th\u1ef1c hi\u1ec7n tr\u1eadt t\u1ef1 an to\u00e0n giao th\u00f4ng"
        },
        {
            "id": 6,
            "catid": 1,
            "cid": 6,
            "sid": 4,
            "title": "Unit 5: Things I do- Leson 6: C2, 3",
            "alias": "Unit-5-Things-I-do-Leson-6-C2-3",
            "author_name": "Tr\u1ea7n V\u0103n L\u00e2m",
            "author_school": "Tr\u01b0\u1eddng THCS H\u01b0\u01a1ng L\u1ea1c",
            "idprovince": 6,
            "iddistrict": 0,
            "idward": 0,
            "fileimage": "",
            "introtext": "Unit 5:  Things I do- Leson 6: C2, 3"
        },
        {
            "id": 7,
            "catid": 1,
            "cid": 6,
            "sid": 4,
            "title": "Unit 11: What do you eat? Lesson 5: B2, 5",
            "alias": "Unit-11-What-do-you-eat-Lesson-5-B2-5",
            "author_name": "D\u01b0\u01a1ng Th\u1ecb Nga",
            "author_school": "Tr\u01b0\u1eddng THCS B\u1ea1ch \u0110\u1eb1ng",
            "idprovince": 32,
            "iddistrict": 0,
            "idward": 0,
            "fileimage": "",
            "introtext": "Unit 11: What do you eat? Lesson 5: B2, 5"
        },
        {
            "id": 8,
            "catid": 1,
            "cid": 6,
            "sid": 21,
            "title": "\u0110\u1ecbnh d\u1ea1ng \u0111o\u1ea1n v\u0103n",
            "alias": "Dinh-dang-doan-van",
            "author_name": "Nguy\u1ec5n Th\u1ecb Thu H\u01b0\u1eddng, Hu\u1ef3nh B\u1ea3o Thi\u00ean",
            "author_school": "Tr\u01b0\u1eddng THCS-THPT \u0110inh Thi\u1ec7n L\u00fd",
            "idprovince": 1,
            "iddistrict": 0,
            "idward": 0,
            "fileimage": "",
            "introtext": "B\u00e0i \u0110\u1ecbnh d\u1ea1ng \u0111o\u1ea1n v\u0103n, ti\u1ebft 6 m\u00f4n tin h\u1ecdc l\u1edbp 6"
        },
        {
            "id": 9,
            "catid": 1,
            "cid": 6,
            "sid": 21,
            "title": "\u0110\u1ecbnh d\u1ea1ng k\u00fd t\u1ef1",
            "alias": "Dinh-dang-ky-tu",
            "author_name": "Nguy\u1ec5n Th\u1ecb Thu H\u01b0\u1eddng, Hu\u1ef3nh B\u1ea3o Thi\u00ean",
            "author_school": "Tr\u01b0\u1eddng THCS-THPT \u0110inh Thi\u1ec7n L\u00fd",
            "idprovince": 1,
            "iddistrict": 0,
            "idward": 0,
            "fileimage": "",
            "introtext": "B\u00e0i \u0110\u1ecbnh d\u1ea1ng k\u00fd t\u1ef1, ti\u1ebft 48 m\u00f4n Tin h\u1ecdc l\u1edbp 6"
        },
        {
            "id": 10,
            "catid": 1,
            "cid": 6,
            "sid": 21,
            "title": "Information and ICT (Th\u00f4ng tin v\u00e0 Tin h\u1ecdc)",
            "alias": "Information-and-ICT-Thong-tin-va-Tin-hoc",
            "author_name": "Nguy\u1ec5n Th\u1ecb Thu H\u01b0\u1eddng, Hu\u1ef3nh B\u1ea3o Thi\u00ean",
            "author_school": "Tr\u01b0\u1eddng THCS-THPT \u0110inh Thi\u1ec7n L\u00fd",
            "idprovince": 1,
            "iddistrict": 0,
            "idward": 0,
            "fileimage": "",
            "introtext": "B\u00e0i Th\u00f4ng tin v\u00e0 Tin h\u1ecdc, ti\u1ebft 63 m\u00f4n Tin h\u1ecdc l\u1edbp 6"
        }
    ]
}
```