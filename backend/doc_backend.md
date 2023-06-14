# Project: LDC_API

## API Document

---

Backend Documentation For [LDC Project](https://github.com/Gachon-LDC)

## Tested Envirorment

| Name   | Version |
| ------ | ------- |
| Ubuntu | 20.02   |
| python | 3.11    |

### varaibles

-   `{{url}}` hostname to ldc server  
    ex) ldc.com
-   `{{varaible}}` object_id
## Installation
this project's dependancies are locked on pipenv file
```bash
git clone https://github.com/Gachon-LDC/Back-End.git
cd Back-End
bash ./setup.sh
pipenv install
pipenv shell
python manage.py migrate
```
place `weight.pth ` on `Back-End/model` directory
## endpoints

-   [auth](./api_auth)
-   [comment](./api_comment)
-   [dance category](./api_dance_category)
-   [video](./api_video)

## ERD

---

![erd](./backend/erd.png)
