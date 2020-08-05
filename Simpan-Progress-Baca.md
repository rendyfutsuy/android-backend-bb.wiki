Untuk dipakai saat akan menampilkan activity home. cara penggunaan sebagai berikut.

## 1. Base URL
|   |   |
|---|---|
|**Method**	| POST| 
|**Web Url**	| `{base_url}/api/v1/save/progress`| 

## 2. Header
### API
|   |   |   |   |
|---|---|---|---|
|**Parameter**	| **Mandotary**| **Value**| **Description**| 
| Accept| Y| application/json|
| Authorization| Y| Bearer + (Token)|

### Body
|   |   |   |   |
|---|---|---|---|
|**Parameter**	| **Mandotary**| **Type**| **Description**| 
| scripture_ids| Y| array<int>|
| clause_ids| Y| array<int>|
| verse_ids| Y| array<int>|

## 3. Responses
### 3.1 Success per-Verse
Code: **200**
#### parameters
```
{
    "scriptures": [
       65: [ // id scripture di database
         “clauses”: [
           1: [
            “verses”: [
                1, // id verse di database
                2,
                3,
                4,
                5
             ],
           ],
         ],
       ]
     ],
}
```
#### result
```
{
    "messages": "Hapalan telah tersimpan",
}
```

### 3.1 Success per-Clause
Code: **200**
#### parameters
```
{
    "scriptures": [
       65: [
         “clauses”: [
           1,
         ],
       ]
     ],
}
```
#### result
```
{
    "messages": "Hapalan telah tersimpan",
}
```

### 3.1 Success per-Scriptures
Code: **200**
#### parameters
```
{
    "scriptures": [
       65,
     ],
}
```
#### result
```
{
    "messages": "Hapalan telah tersimpan",
}
```
