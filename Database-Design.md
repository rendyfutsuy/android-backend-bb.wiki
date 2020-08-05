
## 1. User
|   |   |   |
|---|---|---|
**Name**             | **type**                |       **desc**                  |
id                | increment  (BigInt) |                               |
email             | string              |                               |
username          | string              |                               |
password          | string              |                               |
level             | int                 |                               |
avatar            | string              |                               |
activation_code   | string              |                               |
email_verified_at | datetime            |                               |
banned_at         | datetime            |                               |
deleted_at        | datetime            |                               |
meta              | array               | data seperti, nama lengkap,   tanggal lahir, foto profil dan nomor telepon.            |


## 2. PhoneReset
|   |   |   |
|---|---|---|
**Name**             | **type**                |       **desc**                   |
id                | increment  (BigInt) |                               |
user_id           | BigInt              |                               |
phone             | string              |                               |
activation_code   | string              |                               |
expires_at        | datetime            |                               |
deleted_at        | datetime            |                               |



## 3. EmailReset
|   |   |   |
|---|---|---|
**Name**              | **type**                |       **desc**                    |
id                | increment  (BigInt) |                               |
user_id           | BigInt              |                               |
email             | string              |                               |      
activation_code   | string              |                               |
expires_at        | datetime            |                               |
deleted_at        | datetime            |                               |

## 4. Testament
|   |   |   |
|---|---|---|
**Name**             | **type**                |       **desc**                  |

## 5. Verse
|   |   |   |
|---|---|---|
**Name**             | **type**                |       **desc**                  |

## 6. Activity
|   |   |   |
|---|---|---|
**Name**             | **type**                |       **desc**                  |
