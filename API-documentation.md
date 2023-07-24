# API DOC


##### Get Users

- Method: **GET**
- URL:  ```/api/users```
- Params: 

  |  field | type     | Is it necessary | remark                            |
  |----|----------|-----------------|-----------------------------------|
  | page | int      | no              | default 1                         |
  | pageSize | int      | no              | default 10                        |
  | is_active | int      | no              | in 0,1                            |
  | is_member | int      | no              | in 0,1                            |
  | user_type | string      | no              | character with comma like 1,2,3   |
  | last_login_start_at | datetime | no              | for example : 2019-10-20 20:07:33 |
  | last_login_end_at | datetime     | no              | for example : 2019-10-20 20:07:33 |
- Headers：
- Body:





##### Success Response

```
{
    "success": true,
    "data": {
        "totalItems": 8,
        "currentPage": 1,
        "pageSize": 10,
        "items": [
            {
                "id": 328,
                "username": "test_328_user",
                "email": "test_328@tnc.com",
                "is_active": 1,
                "is_member": 1,
                "last_login_at": {
                    "date": "2020-10-20 20:07:33.000000",
                    "timezone_type": 3,
                    "timezone": "UTC"
                },
                "user_type": 1
            },
            {
                "id": 476,
                "username": "test_476_user",
                "email": "test_476@tnc.com",
                "is_active": 1,
                "is_member": 1,
                "last_login_at": {
                    "date": "2020-10-01 05:48:38.000000",
                    "timezone_type": 3,
                    "timezone": "UTC"
                },
                "user_type": 1
            },
            {
                "id": 581,
                "username": "test_581_user",
                "email": "test_581@tnc.com",
                "is_active": 1,
                "is_member": 1,
                "last_login_at": {
                    "date": "2020-10-01 08:21:12.000000",
                    "timezone_type": 3,
                    "timezone": "UTC"
                },
                "user_type": 1
            },
            {
                "id": 603,
                "username": "test_603_user",
                "email": "test_603@tnc.com",
                "is_active": 1,
                "is_member": 1,
                "last_login_at": {
                    "date": "2020-10-20 17:54:15.000000",
                    "timezone_type": 3,
                    "timezone": "UTC"
                },
                "user_type": 1
            },
            {
                "id": 606,
                "username": "test_606_user",
                "email": "test_606@tnc.com",
                "is_active": 1,
                "is_member": 1,
                "last_login_at": {
                    "date": "2020-10-20 08:36:33.000000",
                    "timezone_type": 3,
                    "timezone": "UTC"
                },
                "user_type": 1
            },
            {
                "id": 614,
                "username": "test_614_user",
                "email": "test_614@tnc.com",
                "is_active": 1,
                "is_member": 1,
                "last_login_at": {
                    "date": "2020-10-17 15:14:36.000000",
                    "timezone_type": 3,
                    "timezone": "UTC"
                },
                "user_type": 1
            },
            {
                "id": 647,
                "username": "test_647_user",
                "email": "test_647@tnc.com",
                "is_active": 1,
                "is_member": 1,
                "last_login_at": {
                    "date": "2020-10-19 20:24:39.000000",
                    "timezone_type": 3,
                    "timezone": "UTC"
                },
                "user_type": 1
            },
            {
                "id": 652,
                "username": "test_652_user",
                "email": "test_652@tnc.com",
                "is_active": 1,
                "is_member": 1,
                "last_login_at": {
                    "date": "2020-10-14 15:09:16.000000",
                    "timezone_type": 3,
                    "timezone": "UTC"
                },
                "user_type": 1
            }
        ]
    }
}
```


##### Error Response

- Params error
```
{
    "success": false,
    "error": {
        "message": "Invalid parameters",
        "details": {
            "[user_type][2]": "The value you selected is not a valid choice."
        }
    }
}
```
```
{
    "success": false,
    "error": {
        "message": "Invalid parameters",
        "details": {
            "[is_active]": "The value you selected is not a valid choice."
        }
    }
}
```