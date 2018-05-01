## Interface `Authentication/getAccessToken` 接口

Obtain AccessToken 获取AccessToken

### Description 说明

General API queries (ban,unban,check etc) require `AccessToken`, instead of the secret key, for authorization. This make sure you `key` is always safe. The API returns an `AccessToken` with limited validity.  
一般的请求（比如ban、unban、check）需要AccessToken，而不是key，进行认证。此举能基本保证你的`key`安全。请求后API会返回一个具有一定有效期的`AccessToken`。

### Query 请求

MUST BE **HTTPS**! 必须使用**HTTPS** ！

```
POST /v1/Authentication/getAccessToken HTTP/1.1
Host: api.uniban.net
Content-Type: application/json
Content-Length: <length of content>

{
  "encrypted_key": "sha1(substr(<key>,0,32))+substr(<key>,32,32)",
  "name": "<name>",
  "software": "<software>",
  "version": "<version>",
  "category": "<category>",
  "locale": "<locale>",
}
```

### Variables 参数说明

| variables | Required 必填？ | Descreption 说明                                             |
| --------- | --------------- | ------------------------------------------------------------ |
| key       | YES             | A 64 digit 16bit Secret Key obtained from the website.<br>从网站获取的key，64个16进制数字 |
| name      |                 | Associated with uuid, the name of the server where the server software is in. You can name your server whatever you like as it used for identified your server easily. It is suggested that to offer this during the first API query. When offered second time with a different value, you server name will be changed accordingly in the remote API.<br>和服务器UUID一同用于分辨服务器的一个名称，可自行随意设定。首次访问API时建议提供此名称。当第二次访问并提供此名称时，API将会使用新的名称覆盖旧名称。 |
| software  |                 | Identify your server software with version. Either `Bukkit`, `Spigot`, `Paper` or `BungeeCord`, it should be obtained from your server.<br>服务端软件类型 |
| version   |                 | Version of you server software.<br>服务端版本。              |
| category  | YES             | What type of your server is? eg `Survival`, `Faction`, `Mini-Game`, `RPG`...<br>你的服务器是什么类型的？ |
| locale    |                 | Language setting. Indicate your language. default is en_US.<br>设置你的语言偏好，默认为en_US |

### Returns 返回

```
{
  "access_token": "<access_token>",
  "expire": "<time_stamp>"
}
```

| name   | Description 说明                                             |
| ------ | ------------------------------------------------------------ |
| token  | AccessToken                                                  |
| expire | Timestamp in GMT when the AccessToken will be expire.<br>GMT时区的AccessToken失效时间戳。 |

### Errors 错误

| code | Description 说明                                             |
| ---- | ------------------------------------------------------------ |
| 400  | Bad request. Missing value(s).<br>缺少信息                   |
| 401  | Authentication Failed. Invalid key.<br>认证失败，无效的key。 |
| 403  | Forbidden. Your key might be expired, or you might have exceed the maximum AccessToken request limit.<br>拒绝请求。你可能超出了AccessToken请求上限。 |
| 429  | You have submitted too many requests in a short period of time.<br>超出提交限制，或段时间内提交过多请求。 |
| 498  | Expired key. You should go to the UniBan website to regenerate your key<br>失效的key。你应该去UniBan官网重新生成key。 |
| 500  | Overloaded API.<br>API超载。                                 |