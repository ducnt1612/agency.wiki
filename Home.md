### I. Header Param

| Key | Value |
| ------------- | ------------- |
| Content-Type  | application/json |
| Authorization  | Bearer {{ token }}  |
| username | {{username}} |

### II. Link API
#### URL: http://hrm.gtechvn.org/
| STT | Tên API | Đường dẫn |
| ------------- | ------------- | ------------- |
| 1 | Đăng nhập | api/login |
| 2 | Đăng kí | api/register |
| 3 | Thêm mới sản phẩm | api/product/add |
| 4 | Danh sách sản phẩm | api/product/list |
| 5 | Sửa sản phẩm | api/product/edit |
| 6 | Thêm mới khách hàng | api/customer/add |
| 7 | Danh sách khách hàng | api/customer/list |
| 8 | Sửa khách hàng | api/customer/edit |
| 9 | Thêm vào giỏ hàng khi <br /> có khách hàng | api/quote/create |
| 10 | Thêm vào giỏ hàng khi <br /> không có khách hàng | api/quote/create |
| 11 | Xoá sản phẩm trong giỏ hàng <br /> khi không có khách hàng | api/quote/delete-quote-item |
| 12 | Xoá sản phẩm trong giỏ hàng <br /> khi có khách hàng | api/quote/delete-quote-item |
| 13 | Lấy cấu hình chiết khấu <br /> theo loại khách hàng <br />( không truyền vào type thì lấy cả hai) | api/quote/delete-quote-item |
| 14 | Tạo cấu hình chiết khấu <br /> hoặc sửa cấu hình chiết khấu | api/config-discount-member/create |
| 15 | lấy ra cấu hình số tiền lên VIP | api/config-vip/detail |
| 16 | Tạo cấu hình VIP hoặc sửa cấu hình VIP | api/config-discount-member/create |
| 17 | lấy ra cấu hình số tiền lên điểm thưởng | api/config-switch-point/detail |
| 18 | Tạo cấu hình điêm thưởng hoặc <br /> sửa cấu hình điểm thưởng | api/config-discount-member/create |
| 19 | Tạo đơn hàng khi không có khách hàng | api/order/create |
| 20 | Tạo đơn hàng khi có khách hàng | api/order/create |
| 21 | Xem lịch sử order | api/order/list |
| 22 | Xem lịch sử order chi tiết | api/order/detail/{id} |


#### 1. Đăng nhập
- Đường dẫn : {{url}}/api/login
- Phương thức : **POST**
- Type : **JSON**
- Params :
```
  {
        "username": (string) "vanha1",
	"password": (string) "123456"
  }
```
- Success : 
```
  {
    "code": "200",
    "status": "success",
    "message": "Đăng nhập thành công",
    "data": {
               "id": 1,
               "username": (string) "vanha",
               "full_name": (string) "Lê Vân Hạ",
               "phone": (string) "0962644778",
               "email": (string) "vanha@gmail.com",
               "avatar": (string) null,
               "address": (string) "Hà Đông",
               "token": (string) "1583250220c4ca4238a0b923820dcc509a6f75849b",
               "created_at": (string) "2020-03-03 21:57:01",
               "updated_at": (string) "2020-03-03 22:47:31"
            }
  }
```
- Error: 
```
  {
      "code": "403",
      "status": "error",
      "message": "Mật khẩu không chính xác!"
  }
```

#### 2. Đăng ký
- Đường dẫn : {{url}}/api/register
- Phương thức : **POST**
- Type : **Form data**
- Params :
```
     "username": (string) "ducsieubeo",
     "password": (string) "123456"
     "password_confirmation": (string) "123456"
     "full_name": (string) "Đức béo"
     "address": (string) "Ha Dong"
     "phone": (string) "0987898792"
     "email": (string) "a@gmail.com"
     "avatar": (FILE) "a.png"
```
- Success : 
```
  {
    "code": "200",
    "status": "success",
    "message": "Tạo tài khoản thành công",
    "data": {
        "username": "ducsieubeo",
        "full_name": "Đức béo",
        "phone": "096789876",
        "email": "hynka94@gmail.com",
        "address": "Hà Đông",
        "updated_at": "2020-03-04 15:33:58",
        "created_at": "2020-03-04 15:33:58",
        "id": 6,
        "token": "15833360381679091c5a880faf6fb5e6087eb1b2dc",
        "avatar": "http://agency.test.vn:8888/storage/upload/158333603895988.jpg"
      }
  }
```
- Error: 
```
  {
    "code": "403",
    "status": "error",
    "message": "Đã tồn tại tài khoản"
  }
```

#### 3. Thêm mới sản phẩm
- Đường dẫn : {{url}}/api/product/add
- Phương thức : **POST**
- Type : **Form data**
- Params :

##### Note: discount_rate sẽ tính theo (%)
```
     "name": (string) "Dua hau ngot",
     "code": (string) "dh1"
     "qty": (string) "100"
     "price": (string) "50000"
     "discount_rate": (string) "3"
     "unit": (string) "KG"
     "image[]": (FILE) "a.png;b.png"
```
- Success : 
```
  {
    "code": "200",
    "status": "success",
    "message": "Tạo sản phẩm thành công",
    "data": {
        "product_name": "Dưa hấu ngọt",
        "product_code":"dh1",
        "product_qty": "100",
        "product_price": "50000",
        "product_unit": "KG",
        "product_discount_rate": "10",
        "product_discount_price": "45000",
        "product_medias": [
            "http://agency.test.vn:8888/storage/upload/158342499295243.jpg",
            "http://agency.test.vn:8888/storage/upload/158342499263707.jpg"
        ]
    }
  }
```
- Error: 
```
  {
    "code": "400",
    "status": "error",
    "message": "Đã tồn tại mã sản phẩm"
  }
```

#### 4. Danh sách sản phẩm
- Đường dẫn : {{url}}/api/product/list
- Phương thức : **POST**
- Type : **JSON**
- Params :
```
  {
    "page" : "1",
    "product_name" : "",
    "code" : ""
  }

```
- Success : 
```
  {
    "code": "200",
    "status": "success",
    "message": "Lấy danh sách sản phẩm thành công",
    "data": [
        {
            "stt": 1,
            "product_id": 7,
            "product_name": "Bánh mỳ",
            "product_code": "bm1",
            "product_price": "5000",
            "product_qty": "100",
            "product_qty_pending": "0",
            "product_qty_available": "100",
            "unit": "cái",
            "product_discount_rate": "2",
            "product_discount_price": "4900",
            "medias": [
                "http://agency.test.vn:8888/storage/upload/158363209283176.jpg"
            ]
        },
        {
            "stt": 2,
            "product_id": 8,
            "product_name": "Truyện tranh Naruto",
            "product_code": "naruto1",
            "product_price": "20000",
            "product_qty": "100",
            "product_qty_pending": "0",
            "product_qty_available": "100",
            "unit": "quyển",
            "product_discount_rate": "2",
            "product_discount_price": "19600",
            "medias": [
                "http://agency.test.vn:8888/storage/upload/158363214745358.jpg",
                "http://agency.test.vn:8888/storage/upload/158363214770438.jpg"
            ]
        },
        {
            "stt": 3,
            "product_id": 9,
            "product_name": "Dưa hấu không ngọt",
            "product_code": "dhn1",
            "product_price": "100000",
            "product_qty": "100",
            "product_qty_pending": "0",
            "product_qty_available": "100",
            "unit": "KG",
            "product_discount_rate": "5",
            "product_discount_price": "95000",
            "medias": [
                "http://agency.test.vn:8888/storage/upload/158364508956600.jpg"
            ]
        }
    ],
    "total_page": 1
  }
```
- Error: 
```
  {
    "code": "400",
    "status": "error",
    "message": "Lấy danh sách sản phẩm không thành công"
  }
```

#### 5. Sửa sản phẩm
- Đường dẫn : {{url}}/api/product/edit
- Phương thức : **POST**
- Type : **Form data**
- Params :
##### Note: trường nào đưa vào thì mới bắt đầu check để sửa, sửa số lượng sẽ ở API khác
```
     "id": 9
     "name": (string) "Dua hau khá ngọt",
     "code": (string) "dh1"
     "price": (string) "100000"
     "discount_rate": (string) "3"
     "unit": (string) "KG"
     "image[]": (FILE) "c.png"
```
- Success : 
```
  {
    "code": "200",
    "status": "success",
    "message": "Cập nhật sản phẩm thành công",
    "data": {
        "product_name": "Dưa hấu khá ngọt",
        "product_code":"dh1",
        "product_qty": "100",
        "product_price": "100000",
        "product_unit": "KG",
        "product_discount_rate": "10",
        "product_discount_price": "95000",
        "product_medias": [
            "http://agency.test.vn:8888/storage/upload/158342499295243.jpg",
        ]
    }
  }
```
- Error: 
```
  {
    "code": "400",
    "status": "error",
    "message": "Đã tồn tại mã sản phẩm"
  }
```

#### 6. Thêm mới khách hàng
- Đường dẫn : {{url}}/api/customer/add
- Phương thức : **POST**
- Type : **Form data**
- Params :
```
     "customer_name": (string) "Nguyễn Đức Béo",
     "customer_phone": (string) "0987898767"
     "avatar": (FILE) "a.png"
```
- Success : 
```
  {
    "code": "200",
    "status": "success",
    "message": "Tạo khách hàng thành công",
    "data": {
        "user_id": 1,
        "customer_name": "Nguyễn Đức Béo",
        "customer_phone": "0962644778",
        "customer_point": 0,
        "customer_type": 0,
        "customer_total_amount": 0,
        "updated_at": "2020-03-08 06:29:43",
        "created_at": "2020-03-08 06:29:43",
        "id": 2,
        "customer_avatar": "http://agency.test.vn:8888/storage/upload/158364898360516.jpg"
    }
  }
```
- Error: 
```
  {
    "code": "400",
    "status": "error",
    "message": "Đã tồn tại mã khách hàng với số điện thoại này"
  }
```

#### 7. Danh sách khách hàng
- Đường dẫn : {{url}}/api/customer/list
- Phương thức : **POST**
- Type : **JSON**
- Params :
```
  {
    "page" : "1",
    "customer_name" : "",
    "customer_phone" : ""
  }

```
- Success : 
```
  {
    "code": "200",
    "status": "success",
    "message": "Lấy danh sách khách hàng thành công",
    "data": [
        {
            "stt": 1,
            "customer_id": 2,
            "customer_name": "Nguyễn Đức Béo",
            "customer_phone": "0962644778",
            "customer_point": "0",
            "customer_type": "0",
            "customer_total_amount": "0",
            "customer_avatar": ""
        },
        {
            "stt": 2,
            "customer_id": 3,
            "customer_name": "Nguyễn Vũ Ngọc Diệp",
            "customer_phone": "0962644770",
            "customer_point": "0",
            "customer_type": "0",
            "customer_total_amount": "0",
            "customer_avatar": ""
        }
    ],
    "total_page": 1
  }
```
- Error: 
```
  {
    "code": "400",
    "status": "error",
    "message": "Lấy danh sách khách hàng không thành công"
  }
```

#### 8. Sửa khách hàng
- Đường dẫn : {{url}}/api/customer/edit
- Phương thức : **POST**
- Type : **Form data**
- Params :
```
     "customer_name": (string) "Đức Siêu Béo",
     "customer_phone": (string) "0987898000",
     "customer_point": (string) "1000"
     "avatar": (FILE) "a.png"
```
- Success : 
```
  {
    "code": "200",
    "status": "success",
    "message": "Cập nhật thông tin khách hàng thành công",
    "data": {
        "customer_id": 2,
        "customer_name": "Đức Siêu Béo",
        "customer_phone": "0909890098",
        "customer_type": "0",
        "customer_point": "1000",
        "customer_total_amount": "0",
        "customer_avatar": "http://agency.test.vn:8888/storage/upload/158365100355687.jpg"
    }
}
```
- Error: 
```
  {
    "code": "400",
    "status": "error",
    "message": "Cập nhật thông tin khách hàng không thành công"
  }
```
#### 9. Thêm vào giỏ hàng khi có khách hàng
- Đường dẫn : {{url}}/api/quote/create
- Phương thức : **POST**
- Type : **JSON**
- Params :
```
   {
       "customer_id" : "2",
       "product_id" : "7",
       "product_qty" : "10",
       "note" : "adu"

   }

```
- Success : 
```
  {
    "code": "200",
    "status": "success",
    "message": "Thêm sản phẩm vào giỏ hàng thành công",
    "data": {
        "id": 8,
        "user_id": 1,
        "user_name": "Lê Vân Hạ",
        "customer_id": 2,
        "customer_name": "Đức Siêu Béo",
        "customer_phone": "0909890098",
        "total_amount": 3518000,
        "shipping_address": null,
        "note": "adu",
        "discount_amount": "4000",
        "total_amount_receive": 3514000,
        "status": "moi",
        "created_at": "2020-03-15 14:45:11",
        "updated_at": "2020-03-15 15:45:00",
        "customer_point" : 0
        "quote_item": [
            {
                "id": 8,
                "quote_id": 8,
                "product_id": 9,
                "product_name": "Dưa hấu không ngọt",
                "product_code": "dhn1",
                "qty": "40",
                "price": "85500",
                "created_at": "2020-03-15 14:45:11",
                "updated_at": "2020-03-15 15:40:46"
            },
            {
                "id": 9,
                "quote_id": 8,
                "product_id": 7,
                "product_name": "Bánh mỳ",
                "product_code": "bm1",
                "qty": "20",
                "price": "4900",
                "created_at": "2020-03-15 15:41:59",
                "updated_at": "2020-03-15 15:45:00"
            }
        ]
    }
  }
```
- Error: 
```
  {
    "code": "400",
    "status": "error",
    "message": "Thêm sản phẩm vào giỏ hàng không thành công"
  }
```

#### 10. Thêm vào giỏ hàng khi không có khách hàng
- Đường dẫn : {{url}}/api/quote/create
- Phương thức : **POST**
- Type : **JSON**
- Params :
```
   {
       "product_id" : "7",
       "product_qty" : "10",
       "note" : "adu"

   }

```
- Success : 
```
  {
    "code": "200",
    "status": "success",
    "message": "Thêm sản phẩm vào giỏ hàng thành công",
    "data": {
        "id": 13,
        "user_id": 1,
        "user_name": "Lê Vân Hạ",
        "customer_id": null,
        "customer_name": null,
        "customer_phone": null,
        "total_amount": 249900,
        "shipping_address": null,
        "note": "adu",
        "discount_amount": null,
        "total_amount_receive": 249900,
        "status": "moi",
        "created_at": "2020-03-16 13:14:32",
        "updated_at": "2020-03-16 13:22:20",
        "customer_point" : 0,
        "quote_item": [
            {
                "id": 13,
                "quote_id": 13,
                "product_id": 7,
                "product_name": "Bánh mỳ",
                "product_code": "bm1",
                "qty": "35",
                "price": "4900",
                "created_at": "2020-03-16 13:14:32",
                "updated_at": "2020-03-16 13:14:39"
            },
            {
                "id": 16,
                "quote_id": 13,
                "product_id": 8,
                "product_name": "Truyện tranh Naruto",
                "product_code": "naruto1",
                "qty": "4",
                "price": "19600",
                "created_at": "2020-03-16 13:22:20",
                "updated_at": "2020-03-16 13:22:20"
            }
        ]
    }
  }
```
- Error: 
```
  {
    "code": "400",
    "status": "error",
    "message": "Thêm sản phẩm vào giỏ hàng không thành công"
  }
```

#### 11. Xoá sản phẩm trong giỏ hàng khi không có khách hàng
- Đường dẫn : {{url}}/api/quote/delete-quote-item
- Phương thức : **POST**
- Type : **JSON**
- Params :
```
  {
    "quote_id" : "13",
    "quote_item_id" : "17"
  }
```
- Success : 
```
  {
    "code": "200",
    "status": "success",
    "message": "Xoá sản phẩm trong giỏ hàng thành công",
    "data": {
        "id": 13,
        "user_id": 1,
        "user_name": "Lê Vân Hạ",
        "customer_id": null,
        "customer_name": null,
        "customer_phone": null,
        "total_amount": 171500,
        "shipping_address": null,
        "note": "adu",
        "discount_amount": null,
        "total_amount_receive": 171500,
        "status": "moi",
        "created_at": "2020-03-16 13:14:32",
        "updated_at": "2020-03-16 13:55:38",
        "customer_point" : 0,
        "quote_item": [
            {
                "id": 13,
                "quote_id": 13,
                "product_id": 7,
                "product_name": "Bánh mỳ",
                "product_code": "bm1",
                "qty": "35",
                "price": "4900",
                "created_at": "2020-03-16 13:14:32",
                "updated_at": "2020-03-16 13:14:39"
            }
        ]
    }
  }
```
- Error: 
```
  {
    "code": "400",
    "status": "error",
    "message": "Không tồn tại giỏ hàng"
  }
```

#### 12. Xoá sản phẩm trong giỏ hàng khi có khách hàng
- Đường dẫn : {{url}}/api/quote/delete-quote-item
- Phương thức : **POST**
- Type : **JSON**
- Params :
```
 {
    "quote_id" : "14",
    "quote_item_id" : "14",
    "customer_id": "2"
 }

```
- Success : 
```
  {
    "code": "200",
    "status": "success",
    "message": "Xoá sản phẩm trong giỏ hàng thành công",
    "data": {
        "id": 14,
        "user_id": 1,
        "user_name": "Lê Vân Hạ",
        "customer_id": 2,
        "customer_name": "Đức Siêu Béo",
        "customer_phone": "0909890098",
        "total_amount": 196000,
        "shipping_address": null,
        "note": "adu",
        "discount_amount": "4000",
        "total_amount_receive": 192000,
        "status": "moi",
        "created_at": "2020-03-16 13:15:05",
        "updated_at": "2020-03-16 14:14:36",
        "customer_point" : 0,
        "quote_item": [
            {
                "id": 15,
                "quote_id": 14,
                "product_id": 8,
                "product_name": "Truyện tranh Naruto",
                "product_code": "naruto1",
                "qty": "10",
                "price": "19600",
                "created_at": "2020-03-16 13:15:31",
                "updated_at": "2020-03-16 13:15:31"
            }
        ]
    }
  }
```
- Error: 
```
  {
    "code": "400",
    "status": "error",
    "message": "Không tồn tại giỏ hàng"
  }
```

#### 13. lấy cấu hình chiết khấu theo loại khách hàng( không truyền vào type thì lấy cả hai)
- Đường dẫn : {{url}}/api/config-discount-member/list
- Phương thức : **POST**
- Type : **JSON**
- Params :
```
{
    "type" : ""
}

```
- Success : 
```
 {
    "code": "200",
    "status": "success",
    "message": "Lấy cấu hình thành công",
    "data": [
        {
            "id": 1,
            "type": 0,
            "min_amount": "10000",
            "discount_amount": "4000",
            "created_at": "2020-03-09 21:37:58",
            "updated_at": "2020-03-16 22:23:06",
            "user_id": 1
        },
        {
            "id": 2,
            "type": 1,
            "min_amount": "100000",
            "discount_amount": "5000",
            "created_at": "2020-03-09 21:38:08",
            "updated_at": "2020-03-16 22:23:14",
            "user_id": 1
        }
    ]
 }
```
- Error: 
```
  {
    "code": "400",
    "status": "error",
    "message": "Lấy cấu hình không thành công"
  }
```

#### 14. Tạo cấu hình chiết khấu hoặc sửa cấu hình chiết khấu
- Đường dẫn : {{url}}/api/config-discount-member/create
- Phương thức : **POST**
- Type : **JSON**
- Params :
```
  {
    "type" : "0",
    "min_amount" : "100000",
    "discount_amount": "5000"
  }
```
- Success : 
```
 {
    "code": "200",
    "status": "success",
    "message": "Tạo cấu hình thành công",
    "data": {
        "type": "0",
        "min_amount": "100000",
        "discount_amount": "5000",
        "user_id": 1,
        "updated_at": "2020-03-16 15:48:15",
        "created_at": "2020-03-16 15:48:15",
        "id": 6
    }
  }
```
- Error: 
```
  {
    "code": "400",
    "status": "error",
    "message": "Đã tồn tại cấu hình chiết khấu"
  }
```

#### 15. lấy ra cấu hình số tiền lên VIP
- Đường dẫn : {{url}}/api/config-vip/detail
- Phương thức : **GET**

- Success : 
```
 {
    "code": "200",
    "status": "success",
    "message": "Lấy cấu hình vip thành công",
    "data": {
        "id": "1",
        "amount": "100000",
        "user_id": 1,
        "updated_at": "2020-03-16 15:48:15",
        "created_at": "2020-03-16 15:48:15",
    }
  }

  {
    "code": "200",
    "status": "success",
    "message": "Chưa cấu hình vip với đại lý",
    "data": ""
  }
```
- Error: 
```
  {
    "code": "400",
    "status": "error",
    "message": "Đã có lỗi xảy ra"
  }
```

#### 16. Tạo cấu hình VIP hoặc sửa cấu hình VIP
- Đường dẫn : {{url}}/api/config-discount-member/create
- Phương thức : **POST**
- Type : **JSON**
- Params :
```
  {
     "amount" : "100000"
  }
```
- Success : 
```
 {
    "code": "200",
    "status": "success",
    "message": "Cập nhật cấu hình VIP thành công",
    "data": {
        "id": 1,
        "amount": "100000",
        "created_at": "2020-03-17 13:57:25",
        "updated_at": "2020-03-17 13:59:12",
        "user_id": 1
    }
  }
```
- Error: 
```
  {
    "code": "400",
    "status": "error",
    "message": "Cập nhật cấu hình VIP không thành công "
  }
```

#### 17. lấy ra cấu hình số tiền lên điểm thưởng
- Đường dẫn : {{url}}/api/config-switch-point/detail
- Phương thức : **GET**

- Success : 
```
 {
    "code": "200",
    "status": "success",
    "message": "Lấy cấu hình điểm thưởng thành công",
    "data": {
        "id": "1",
        "amount": "5000",
        "user_id": 1,
        "updated_at": "2020-03-16 15:48:15",
        "created_at": "2020-03-16 15:48:15",
    }
  }

  {
    "code": "200",
    "status": "success",
    "message": "Chưa cấu hình điểm thưởng với đại lý",
    "data": ""
  }
```
- Error: 
```
  {
    "code": "400",
    "status": "error",
    "message": "Đã có lỗi xảy ra"
  }
```

#### 18. Tạo cấu hình điêm thưởng hoặc sửa cấu hình điểm thưởng
- Đường dẫn : {{url}}/api/config-discount-member/create
- Phương thức : **POST**
- Type : **JSON**
- Params :
```
  {
     "amount" : "6000"
  }
```
- Success : 
```
 {
    "code": "200",
    "status": "success",
    "message": "Cập nhật cấu hình điểm thưởng thành công",
    "data": {
        "id": 1,
        "amount": "6000",
        "created_at": "2020-03-17 13:57:25",
        "updated_at": "2020-03-17 13:59:12",
        "user_id": 1
    }
  }
```
- Error: 
```
  {
    "code": "400",
    "status": "error",
    "message": "Cập nhật cấu hình VIP không thành công "
  }
```

#### 19. Tạo đơn hàng khi không có khách hàng
- Đường dẫn : {{url}}/api/order/create
- Phương thức : **POST**
- Type : **JSON**
- Params :
```
  {
     "quote_id" : "13"
  }
```
- Success : 
```
  {
    "code": "200",
    "status": "success",
    "message": "Tạo đơn hàng thành công",
    "data": {
        "quote_id": 13,
        "user_id": 1,
        "user_name": "Lê Vân Hạ",
        "total_amount": "171500",
        "note": "adu",
        "discount_amount": null,
        "total_amount_receive": "171500",
        "status": "hoan_thanh",
        "updated_at": "2020-03-18 13:58:25",
        "created_at": "2020-03-18 13:58:25",
        "id": 1,
        "item": [
            {
                "id": 1,
                "order_id": 1,
                "product_id": 7,
                "product_name": "Bánh mỳ",
                "product_code": "bm1",
                "qty": "35",
                "price": "4900",
                "created_at": "2020-03-18 20:58:25",
                "updated_at": "2020-03-18 20:58:25",
                "product_discount_rate": null
            }
        ]
    }
  }
```
- Error: 
```
  {
    "code": "400",
    "status": "error",
    "message": "Không tồn tại giỏ hàng"
  }
```

#### 20. Tạo đơn hàng khi có khách hàng
- Đường dẫn : {{url}}/api/order/create
- Phương thức : **POST**
- Type : **JSON**
- Params :
```
  {
     "quote_id" : "13",
     "point" : "10"
  }
```
- Success : 
```
  {
    "code": "200",
    "status": "success",
    "message": "Tạo đơn hàng thành công",
    "data": {
        "quote_id": 20,
        "user_id": 1,
        "user_name": "Lê Vân Hạ",
        "customer_id": 2,
        "customer_name": "Đức Siêu Béo",
        "customer_phone": "0909890098",
        "total_amount": "78400",
        "note": "adu",
        "discount_amount": 70000,
        "total_amount_receive": 8400,
        "status": "hoan_thanh",
        "point_used": "70",
        "updated_at": "2020-03-18 15:46:47",
        "created_at": "2020-03-18 15:46:47",
        "id": 11,
        "item": [
            {
                "id": 8,
                "order_id": 11,
                "product_id": 8,
                "product_name": "Truyện tranh Naruto",
                "product_code": "naruto1",
                "qty": "4",
                "price": "19600",
                "created_at": "2020-03-18 22:46:47",
                "updated_at": "2020-03-18 22:46:47",
                "product_discount_rate": null
            }
        ]
    }
  }
```
- Error: 
```
  {
    "code": "400",
    "status": "error",
    "message": "Không đủ điểm đổi thưởng"
  }
```

#### 21. Xem lịch sử order
- Đường dẫn : {{url}}/api/order/list
- Phương thức : **POST**
- Type : **JSON**
- Note : ** Nếu muốn lấy tất cả order thì truyền "all_order" vào customer_name, k truyền thì sẽ lấy những order mà không có khách hàng, truyền tên khách thì lấy ra order tên khách hàng như bình thường **
- Params :
```
  {
     "customer_name" : "",
     "status" : "",
     "page" : 1
  }
```
- Success : 
```
  {
    "code": "200",
    "status": "success",
    "message": "Lấy danh sách đơn hàng thành công",
    "data": [
        {
            "id": 1,
            "quote_id": 13,
            "user_id": 1,
            "user_name": "Lê Vân Hạ",
            "customer_id": null,
            "customer_name": null,
            "customer_phone": null,
            "total_amount": "171500",
            "shipping_address": null,
            "note": "adu",
            "discount_amount": null,
            "total_amount_receive": "171500",
            "status": "hoan_thanh",
            "created_at": "2020-03-18 13:58:25",
            "updated_at": "2020-03-18 21:01:31",
            "point_used": "0"
        }
    ],
    "total_page": 1
  }
```
- Error: 
```
  {
    "code": "400",
    "status": "error",
    "message": "Xảy ra lỗi khi lấy danh sách đơn hàng"
  }
```

#### 22. Xem lịch sử order chi tiết
- Đường dẫn : {{url}}/api/order/detail/{id}
- Phương thức : **GET**
- Success : 
```
  {
    "code": "200",
    "status": "success",
    "message": "Lấy chi tiết đơn hàng thành công",
    "data": {
        "id": 6,
        "quote_id": 15,
        "user_id": 1,
        "user_name": "Lê Vân Hạ",
        "customer_id": 2,
        "customer_name": "Đức Siêu Béo",
        "customer_phone": "0909890098",
        "total_amount": "78400",
        "shipping_address": null,
        "note": "adu",
        "discount_amount": "0",
        "total_amount_receive": "78400",
        "status": "hoan_thanh",
        "created_at": "2020-03-18 15:38:00",
        "updated_at": "2020-03-18 15:38:00",
        "point_used": "0",
        "item": [
            {
                "id": 3,
                "order_id": 6,
                "product_id": 8,
                "product_name": "Truyện tranh Naruto",
                "product_code": "naruto1",
                "qty": "4",
                "price": "19600",
                "created_at": "2020-03-18 22:38:00",
                "updated_at": "2020-03-18 22:38:00",
                "product_discount_rate": null
            }
        ]
    }
  }
```
- Error: 
```
  {
    "code": "400",
    "status": "error",
    "message": "Xảy ra lỗi khi lấy đơn hàng"
  }
```