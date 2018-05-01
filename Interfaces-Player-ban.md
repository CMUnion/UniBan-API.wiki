## Interface `Player/ban` 接口
Submit player ban (list). 提交玩家封禁（列表）
### Description 说明
#TODO
### Query 请求
MUST BE **HTTPS**! 必须使用**HTTPS** ！
```
POST /v1/Player/ban HTTP/1.1
Host: api.uniban.net
Content-Type: application/json
Content-Length: <length of content>
Authorization: UniBan <AccessToken>

{
  "players": [
    {
      "display_name": "<display_name>",
      "uuid": "<player_uuid>",
      "type": "<player_type>",
      "ip": "<player_ip>",
      "reason": "<reason>",
      "duration": "<time_in_seconds>",
      "this_server_only": "<this_server_only>",
      "sign": "hmac_sha1(sha1(<player_name>+<player_uuid>+<reason>+<duration>+<AccessToken>),<key>)"
    },
    {
      "display_name": "<display_name>",
      "uuid": "<player_uuid>",
      "type": "<player_type>",
      "ip": "<player_ip>",
      "reason": "<reason>",
      "duration": "<time_in_seconds>",
      "sign": "hmac_sha1(sha1(<player_name>+<player_uuid>+<reason>+<duration>+<AccessToken>),<key>)"
    }
  ]
}
```
### Variables 参数说明
|variables|Required 必填？|Descreption 说明|
|--|--|--|
|AccessToken|YES|The [AccessToken](Interfaces-Authentication-getAccessToken).<br>从API获取的[AccessToken](Interfaces-Authentication-getAccessToken)。|
|display_name||!Must be encrypted with Base64! The display name of the player that you want to ban, in Base64 format.<br>！必须使用Base64加密！被封禁的玩家名字。|
|player_uuid|YES|The uuid of the player that you want to ban.<br>被封禁的玩家UUID。|
|player_ip|YES|The IP address of the player.<br>被封禁的玩家IP地址。|
|player_type|YES|Indicate whether if the player is `0` for Premium or `1` for Offline.<br>玩家类型是`0`正版还是`1`离线。|
|reason|YES|!Must be encrypted with Base64! Ban for what reason.<br>！必须使用Base64加密！封禁理由。|
|time_in_second||Duration of time in seconds.<br>封禁时长。|
|this_server_only||`true` or `false` should this player get ban only on this server only? default is `false` so this player will get ban across all of you other servers.<br>这个玩家是否仅被这个服务器封禁？默认是`false`即这个玩家会在你的其它服务器同时封禁。|
### Returns 返回
```
HTTP/1.1 200 OK
Content-Length: <length-of-content>
Connection: keep-alive
Content-Type: application/json
Date: xxx, xx, xxx 20xx xx:xx:xx GMT
Server: xxx

{
  "status": "OK/Failed",
  "status_code": 200
}
```
|name|Description 说明|
|--|--|
|status||
|status_code|Timestamp in GMT when the AccessToken will be expire.<br>GMT时区的AccessToken失效时间戳。|
### Errors 错误
|status_code|Description 说明|
|--|--|
|200|OK Submission successed.<br>提交成功。|
|400|Bad request. Missing value(s).<br>缺少信息|
|401|Authentication Failed. Invalid AccessToken.<br>认证失败，无效的AccessToken。|
|402|Quota exceeded.<br>超出提交容量。|
|403|Format error. `sign` might be wrong.<br>格式错误，`sign`和提交内容不匹配。|
|429|You have submitted too many ban requests in a short period of time.<br>超出提交限制，或段时间内提交过多封禁请求。|
|500|Overloaded API.<br>API超载。|