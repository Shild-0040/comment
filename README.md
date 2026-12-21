# 新增评论

`POST /comment/add` 接收 JSON。下面的例子给资源 `42` 添加一条评论：

```json
{
  "userId": "7",
  "resourceId": "42",
  "module": 1,
  "content": "第二张图的图例看清楚了。",
  "score": 4
}
```

[控制器](Roxy-comment-controller/src/main/java/com/shield/controller/CommentController.java) 将两个 ID 转成 `Long`，补齐时间和初始状态。[服务层](Roxy-comment-service/src/main/java/com/shield/service/Impl/CommentSerciceImpl.java) 将 DTO 转为实体，再由 [MyBatis](Roxy-comment-orm/src/main/resources/mapper/CommentMapper.xml) 写入 `tb_comment`。返回体的 `data` 表示受影响行数是否大于零。

## 运行边界

- 入口是 [CommentApplication](Roxy-comment-main/src/main/java/com/shield/CommentApplication.java)。运行前需要配置 MySQL，并准备与映射字段匹配的 `tb_comment` 表；仓库未提供建表脚本。
- `GET /comment/query` 与 `POST /comment/delete` 只有路由声明，尚未实现查询和删除。
- 当前写入 SQL 没有保存父评论 ID 或根评论 ID，不能用这条接口建立回复树。
