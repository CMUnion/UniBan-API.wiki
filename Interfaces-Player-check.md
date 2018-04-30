## Interface `Player/check` 接口
Check player ban (list). 检查玩家封禁（列表）
### Description 说明
#TODO
### Query 请求
MUST BE **HTTPS**! 必须使用**HTTPS** ！
```
POST /v1/Player/check HTTP/1.1
Host: api.uniban.net
Content-Type: application/json
Content-Length: <length of content>
Authorization: UniBan <AccessToken>

{
  "check": [
    {
      "display_name": "<player_name>",
      "uuid": "<player_uuid>",
      "type": "<player_type>",
      "ip": "<ip_address>"
    },
    {
      "display_name": "<player_name>",
      "uuid": "<player_uuid>",
      "type": "<player_type>",
      "ip": "<ip_address>"
    }
}
```
### Variables 参数说明
|variables|Required 必填？|Descreption 说明|
|--|--|--|
|AccessToken|YES|The [AccessToken](Interfaces-Authentication-getAccessToken).<br>从API获取的[AccessToken](Interfaces-Authentication-getAccessToken)。|
|display_name|When `player_type`=0|!Must be encrypted with Base64! The display name of the player that you want to ban, in Base64 format.<br>！必须使用Base64加密！被封禁的玩家名字。当player_type是0的时候，此项必须提供。|
|player_uuid|YES|The uuid of the player that you want to ban.<br>被封禁的玩家UUID。|
|player_type|YES|Indicate whether if the player is `0` for Premium or `1` for Offline.<br>玩家类型是`0`正版还是`1`离线。|
|player_ip|YES|The IP address of the player.<br>被封禁的玩家IP地址。|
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
  "status_code": 200,
  "player": [
    {
      "name_history": "<name_history>,<name_history>,<name_history>...",
      "uuid": "<uuid>",
      "type": "<player_type>",
      "ip_range": "<ip_range>",
      "ban_level": 7,
      "reason_keywords": "<reason_keywords>,<reason_keywords>,<reason_keywords>..."
    },
    {
      "name_history": "<name_history>,<name_history>...",
      "uuid": "<uuid>",
      "type": "<player_type>",
      "ip_range": "<ip_range>",
      "ban_level": 5,
      "reason_keywords": "<reason_keywords>,<reason_keywords>..."
    }
  ]
}
```
|name|Description 说明|
|--|--|
|status||
|status_code|Timestamp in GMT when the AccessToken will be expire.<br>GMT时区的AccessToken失效时间戳。|
|name_history|The history of the name of the player whom you want to check. aka what kind of names the player have used? Each one is encrypted with Base64. You need to decrypted those before display.<br>被查询的玩家的名字的历史记录。也就是说这个玩家之前都用过啥名字？每一个名字都用Base64加密过，需要解密才会显示真正的名字。|
|uuid|The uuid of the player that you want to ban.<br>被封禁的玩家UUID。|
|player_type|Indicate whether if the player is `0` for Premium or `1` for Offline.<br>玩家类型是`0`正版还是`1`离线。|
|ip_range|The IP range where the player get banned.<br>被封禁的玩家IP所在地址段。|
|ban_level|[Levels of Ban](Levels_of_Ban) range from 0-10.<br>[Levels of Ban](封禁等级)，0-10。|
|reason_keywords|The keywords of reasons of banned. Each one is encrypted with Base64. You need to decrypted those before display.<br>封禁的理由的关键词。每一个关键词都用Base64加密过，需要解密才会显示。|
### Errors 错误
|status_code|Description 说明|
|--|--|
|200|OK Submission successed.<br>提交成功。|
|400|Bad request. Missing value(s).<br>缺少信息|
|401|Authentication Failed. Invalid AccessToken.<br>认证失败，无效的AccessToken。|
|402|Quota exceeded.<br>超出请求次数容量。|
|429|You have submitted too many ban requests in a short period of time.<br>超出提交限制，或段时间内提交过多封禁请求。|
|500|Overloaded API.<br>API超载。|