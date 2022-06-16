Welcome to the yowmen wiki!

## ERD
![image](https://user-images.githubusercontent.com/19152005/174008436-6c89ff9c-5f76-4677-a789-e7316c0cfcc8.png)


## Model

Account:
- id
- name
- email
- password
- is_verified
- created_at
- updated_at

Account Verification:
- id
- account_id
- token
- expired_at
- is_used
- created_at
- updated_at