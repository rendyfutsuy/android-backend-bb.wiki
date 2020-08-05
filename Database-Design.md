|   |   |   |
|---|---|---|
Name              | type                |       desc                    |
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
meta              | array               | data seperti, nama lengkap,   |
                  |                     | tanggal lahir, foto profil    |
                  |                     | dan nomor telepon.            |


`user_reset_phones` table
|   |   |   |
|---|---|---|
Name              | type                |       desc                    |
id                | increment  (BigInt) |                               |
user_id           | BigInt              |                               |
phone             | string              |                               |
activation_code   | string              |                               |
expires_at        | datetime            |                               |
deleted_at        | datetime            |                               |



`user_reset_emails` table
|   |   |   |
|---|---|---|
Name              | type                |       desc                    |
id                | increment  (BigInt) |                               |
user_id           | BigInt              |                               |
email             | string              |                               |      
activation_code   | string              |                               |
expires_at        | datetime            |                               |
deleted_at        | datetime            |                               |