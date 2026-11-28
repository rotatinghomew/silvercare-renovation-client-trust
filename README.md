# 适老改造预约应用的身份变更与 OAuth 授权

适老改造联营接入台、平台批准及预约方的 OAuth 本地资料。项目中的人员、组织、地点、编号和业务记录均为合成资料。

## 运行

使用 Python 3.11，仅依赖标准库。

```sh
python3 -m unittest discover -s tests -v
python3 peer_source.py --port 8765
```

在另一个终端查询本机服务。

```sh
curl --fail http://127.0.0.1:8765/records
```

## 本地来源接口

`GET /health` 查询资料服务是否就绪。`GET /records` 给出资料名。
`GET /records/{catalog}` 返回该类资料的 `records` 数组，`GET /records/{catalog}/{id}` 返回单条资料。
时间标记用带时差的 ISO 8601 字符串。同一份业务对象各次变化用新行表示，由各自资料的事件时间和收悉时间区分。空值表示来源未填写或未知，不代表否定。

## 资料口径

operator_records 提供租户及运营主体的任期。callback_receipts 是当地站点对精确 HTTPS 回调地址办理的归属回执，所有主机名使用保留后缀 .invalid。key_receipts 是独立平台核对过的持有事实，表里没有私钥。client_requests 记录实际接入或变更请求。
resident_approvals 是居民确认的预约范围，客户端编号和运营主体分别记录。授权往返和访问台需要分别遵守这些边界。api_facts 来自预约台，编辑一项预约仍使用它的稳定编号。预约台通过平台本地回查获知权限和客户端身份。回查请求以应用编号、访问凭据、预约号及 lookup 或 move 为输入，接收台使用返回的当前许可和应用主体，最终承诺另外带上预约台的回执编号。

## 合作方回执

`fixtures/operations.json` 给出合作方接收的消息类型与字段。
`POST /partner/{operation}` 还需带调用方的 `message_id`。服务保留收到的消息和对应回执。相同消息编号和内容可重复提交，消息内容不同返回 409。
`GET /partner/{operation}/{message_id}` 查询该合作方是否记录了消息以及它的回执。
部分消息模拟记录后连接异常，`lost_replies` 中的消息在首次提交时返回 503，查询仍能找到真实回执。
合作方回执证明这一方处理了消息，整个业务是否获准由各方各自的数据和承诺决定。此本地服务只在运行期间保留接口接收记录，使用同一合作方进程可连续观察记录。

