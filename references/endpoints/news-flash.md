# news_flash — 财经快讯（七个信源）

**所需套餐**：PRO 及以上

每次查询一个信源，按北京时间倒序返回，最多 6000 条。Pro 和 Expert 可查询全部七个信源及订阅 WSS。免费试用仅限 REST 的 cls、jin10、sina。

## SDK 方法

```python
qc.news_flash(source, start_date=None, end_date=None, importance=None)
```

返回 `pandas.DataFrame`；无数据时返回空 DataFrame。

## 参数

| 参数 | 说明 |
|---|---|
| `source` | 单个信源，填写其中一个代码：cls (财联社) / jin10 (金十) / sina (新浪) / quantcoda (国际综合) / bloomberg (彭博) / vip (VIP资讯) / reuters (路透) **（必填）** |
| `start_date` | 起始日期 YYYYMMDD |
| `end_date` | 结束日期 YYYYMMDD |
| `importance` | 仅返回重要度 ≥ 此值的快讯（1 = 仅重要） |

## 返回字段

| 字段 | 说明 |
|---|---|
| `source` | 公开信源代码，与请求的 source 一致 |
| `publish_time` | 发布时间 |
| `content_cn` | 快讯内容，优先中文，暂无译文时返回原文 |
| `tags` | 标签 |
| `importance` | 重要度 |
| `url` | 原文链接 |

## 示例

```python
df = qc.news_flash(source='cls')
print(df.head())
```

## 实时推送（WSS）

安装 `websockets>=14`，在环境变量 `QUANTCODA_TOKEN` 中设置 Pro 或 Expert API Key。仅通过 `X-API-Key` 请求头传入。默认订阅全部信源，可在连接地址后加 `?source=quantcoda,vip` 选择信源。

```python
import json, os
from websockets.sync.client import connect

headers = {"X-API-Key": os.environ["QUANTCODA_TOKEN"]}
with connect("wss://quantcoda.com/v1/news/flash", additional_headers=headers) as ws:
    for frame in ws:
        event = json.loads(frame)
        for item in event["items"]:
            print(item["id"], item["source"], item["publish_time"], item["content_cn"])
```

连接或重连先收 `snapshot`，最近 24 小时每个信源最多 300 条。约每 15 秒检查一次，新增或翻译修订发送 `update`，无变化发送 `heartbeat`。`more` 表示本批还有分帧，`failed` 列出暂不可用的信源。按 `id` 去重并更新，`publish_time` 为带北京时间偏移的 ISO 8601 时间，`tags` 为字符串数组。断线期间可能漏讯，可按信源用 REST 回查。
