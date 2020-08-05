Untuk dipakai saat akan menampilkan activity home. cara penggunaan sebagai berikut.

## 1. Base URL
|   |   |
|---|---|
|**Method**	| GET| 
|**Web Url**	| `{base_url}/api/v1/home`| 

## 2. Header
### API
|   |   |   |   |
|---|---|---|---|
|**Parameter**	| **Mandotary**| **Value**| **Description**| 
| Accept| Y| application/json|
| Authorization| Y| Bearer + (Token)|

## 3. Responses
### 3.1 Success
Code: **200**
```
{
    "name": "Rendy",
    “old_testament_progress”: “67%”
    “new_testament_progress”: “20%”
    “total_progress”: “30%”,
}
```
