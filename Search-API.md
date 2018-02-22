# 条目搜索
`GET /search/subject/:keywords`

| Parameter | Desc | Note | Required |
| ------------- | ------------- | ------------- | ------------- |
| keywords  | 关键词  | 需要 URL Encode | ☑️ |
| type  | 类型  | 参考 [Define](https://github.com/bangumi/api/wiki/Define#subject-type) |
| responseGroup  | 返回数据大小  | 参考 [Define](https://github.com/bangumi/api/wiki/Define#response-group) | |
| start  | 开始条数  |  | |
| max_results  | 每页条数  | 最多 20 | |