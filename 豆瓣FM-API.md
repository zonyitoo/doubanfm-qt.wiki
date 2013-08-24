 # 写在前面
* 豆瓣并没有开放 douban.fm 的API

* 以下的分析只是通过抓包，并结合网上前人的研究，猜测参数的作用

以下分析的 douban.fm 接口使用的是 [http://douban.fm/radio](http://douban.fm/radio) 这一个小播放器，它是一个flash写的小播放器，豆瓣用它来开发了 AIR 版桌面客户端。

# API
## 登录接口

使用 douban.fm 并不需要使用豆瓣的 OAuth 认证，只需要简单地把用户名密码 POST 过去，并保存 Token 和 Expire 即可。

* URL: `http://www.douban.com/j/app/login`

* Method: `POST`

* Arguments: 
    
    * `app_name`: `radio_desktop_win`
    
    * `version`: `100`
    
    * `email`: `用户帐号`
    
    * `password`: `明文密码`

* Header: `Content-Type: application/x-www-form-urlencoded`

* Response ( `application/json` )

    * 登录成功``

```json
      {
            "user_id": "<user_id>",
            "err": "ok",
            "token": "<token_string>",
            "expire": "<expire_time_in_millisecond>",
            "r": 0,
            "user_name": "钟小腾",
            "email": "<user_account>"
        }
```

    * 登录失败

```json
        {
            "r": 1,
            "err": "wrong_password"
        }
```