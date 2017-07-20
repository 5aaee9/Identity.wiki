|   环境变量名  |  类型  |                         作用                        |    默认值    |
|:-------------:|:------:|:---------------------------------------------------:|:------------:|
|    DB_HOST    | 字符串 |                到MongoDB数据库的地址                |   localhost  |
|    DB_PORT    |  整数  |               MongoDB数据库所在的端口               |     27017    |
|    DB_NAME    | 字符串 |                 MongoDB所使用的库名                 |   identity   |
|    DB_AUTH    |   0/1  |               MongoDB是否启用身份验证               | 0 //(不启用) |
|    DB_USER    | 字符串 |            MongoDB身份认证所使用的用户名            |      空      |
|    DB_PASS    | 字符串 |             MongoDB身份认证所使用的密码             |      空      |
|      SALT     | 字符串 |        密码加密盐 推荐生成高长度的随机字符串        |   ChangeMe   |
|   MAIL_TYPE   | 字符串 | 邮件提供商类型 可为 mailgun 或者 sendgrid 或者 smtp |    mailgun   |
|  MAIL_SENDER  | 字符串 |                      邮件发送人                     |      空      |
|  MAILGUN_KEY  | 字符串 |                  MailGun的发信密匙                  |      空      |
|  SENDGRID_KEY | 字符串 |                  SendGrid的发信密匙                 |      空      |
|   SMTP_USER   | 字符串 |                 使用SMTP时候的用户名                |      空      |
| SMTP_PASSWORD | 字符串 |                  使用SMTP时候的密码                 |      空      |
|   SMTP_HOST   | 字符串 |                 使用SMTP时候的主机名                |      空      |
|  SMTP_SECURE  |   0/1  |                 SMTP主机是否启用SSL                 | 0 //(不启用) |
|   SMTP_PORT   |  整数  |                    SMTP的发件端口                   |       0      |
|   REDIS_HOST  | 字符串 |                   Redis缓存的地址                   |   127.0.0.1  |
|   REDIS_PORT  |  整数  |                   Redis缓存的端口                   |     6379     |
|   REDIS_AUTH  | 字符串 |              Redis的身份验证 留空则关闭             |      空      |