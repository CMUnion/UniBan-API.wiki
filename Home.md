# Welcome to the UniBan-API wiki! 欢迎查阅UniBan-API文档！
The wiki will serve in both English and Chinese. We will try our best to improve readability of this wiki, some information may only be available in Chinese.

此文档会同时以中文及英文展示。我们会尽可能地提高此wiki的可读性，某些内容仅会以中文形式展示。

# What it does? 这个API能做什么？
This is the API that used by UniBan and UniBan-Website. The API in charge with accepting and querying player ban informations from Minecraft servers as well as server authentication etc.

此API被用于UniBan和UniBan网站，并负责接受来自Minecraft服务器的玩家封禁请求和查询，以及服务器验证等信息。

# Table of Contents 目录
1. [[Home and Overview 首页和概览|Home]]
1. [[Authentication and Encryption 认证及加密|Authentication]]
1. [[General HTTP Headers 一般请求头部|Headers]]
1. [[Returns and Errors 响应及错误|Returns]]
1. [[Interfaces 接口|Interfaces]]
    1. [[Authentication 认证|Interfaces-Authentication]]
        1. [[getAccessToken 获取AccessToken|Interfaces-Authentication-getAccessToken]]
    1. [[Player 玩家|Interfaces-Player]]
        1. [[ban 封禁|Interfaces-Player-ban]]
        1. [[unban 解禁|Interfaces-Player-unban]]
        1. [[check 检查|Interfaces-Player-check]]
        1. [[bulkCheck 批量检查|Interfaces-Player-bulkCheck]]
        1. [[list 列出|Interfaces-Player-list]]
        1. [[count 统计|Interfaces-Player-count]]
    1. [[CrossServer 跨服务器|Interfaces-CrossServer]]
        1. [[pull 导入|Interfaces-CrossServer-pull]]
        1. [[push 推送|Interfaces-CrossServer-push]]
        1. [[exempt 豁免|Interfaces-CrossServer-exempt]]
    1. [[Statistic 统计|Interfaces-Statistic]]
        1. [[quota 用量|Interfaces-Statisticquota]]
        1. [[history 历史记录|Interfaces-Statistic-history]]
1. [[Levels of Ban 封禁等级|Levels_of_Ban]]

# Example 示例
Submit a ban (list) 提交封禁（列表）
```
POST /v1/Player/ban HTTP/1.1
Host: api.uniban.net
Content-Type: application/json
Content-Length: <length of content>
Authorization: UniBan <AccessToken>

{
  "server_uuid": "<server_uuid>",
  "server_name": "<server_name>",
  "server_type": "Bukkit/BungeeCord",
  "locale": "en_US",
  "ban_list": [
    {
      "display_name": "<player_name>",
      "uuid": "<player_uuid>",
      "ip": "<player_ip>",
      "reason": "<reason>",
      "duration": "<time_in_seconds>",
      "limited_on": "<limited_server_uuid>",
      "sign": "hmac_sha1(sha1(<player_name>+<player_uuid>+<reason>+<duration>+<AccessToken>),<key>)"
    },
    {
      "display_name": "<player_name>",
      "uuid": "<player_uuid>",
      "ip": "<player_ip>",
      "reason": "<reason>",
      "duration": "<time_in_seconds>",
      "sign": "hmac_sha1(sha1(<player_name>+<player_uuid>+<reason>+<duration>+<AccessToken>),<key>)"
    }
  ]
}
```
Returns 响应
```
HTTP/1.1 200 OK
Content-Length: <length-of-content>
Connection: keep-alive
Content-Type: application/json
Date: xxx, xx, xxx 20xx xx:xx:xx GMT
Server: xxx

{
  "status": "OK/Failed",
  "error_code": 200,
  "players": [
    {
      "display_name": "<player_name>",
      "uuid": "<player_uuid>",
      "ip": "<player_ip>",
      "status": "success"
    },
    {
      "display_name": "<player_name>",
      "uuid": "<player_uuid>",
      "ip": "<player_ip>",
      "status": "failed",
      "failed_reason": "not a valid player etc"
    }
  ]
}
```
