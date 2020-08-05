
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
meta              | array               | data seperti, nama lengkap,   tanggal lahir dan nomor telepon.            |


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
id                | increment  (BigInt) |                               |
name                | increment  (BigInt) |                               |

## 5. Scripture
|   |   |   |
|---|---|---|
**Name**             | **type**                |       **desc**                  |
id                | increment  (BigInt) |                               |
name                | increment  (BigInt) |                               |
testament_id            | BigInt                 |                               |

## 6. Verse
|   |   |   |
|---|---|---|
**Name**             | **type**                |       **desc**                  |
id                | increment  (BigInt) |                               |
verse_number            | int                 |                               |
clause            | int                 |                               |
scripture_id            | BigInt                 |                               |
contents            | LongText                 |                               |


## 7. VerseLog
|   |   |   |
|---|---|---|
**Name**             | **type**                |       **desc**                  |
id                | increment  (BigInt) |                               |
verse_id          | BigInt              |                               |
user_id           | BigInt              |                               |
note              | text                |                               |

## 8. Activity
|   |   |   |
|---|---|---|
**Name**             | **type**                |       **desc**                  |
id                | increment  (BigInt) |                               |
details          | array              |                               |
user_id           | BigInt              |                               |
activity_code              | int                |                               |
type              | int                |                               |

