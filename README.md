# Roxy · Java 评论服务

一个练习 Java 服务分层的 Maven 多模块项目。沿着 `POST /comment/add` 这条路径，可以看到一条评论从请求参数变成数据库记录的过程。

## 一条评论如何写入

1. [CommentController](Roxy-comment-controller/src/main/java/com/shield/controller/CommentController.java) 接收用户、资源、内容和评分，初始化状态、点赞数与时间，组装 DTO。
2. [CommentSerciceImpl](Roxy-comment-service/src/main/java/com/shield/service/Impl/CommentSerciceImpl.java) 在服务层把 DTO 转换为评论实体，调用数据访问层。
3. [CommentMapper](Roxy-comment-orm/src/main/java/com/shield/mapper/CommentMapper.java) 对应 [MyBatis 插入语句](Roxy-comment-orm/src/main/resources/mapper/CommentMapper.xml)，向 `tb_comment` 写入一条记录。
4. 控制器根据受影响行数返回写入结果。

## 实现边界

| 路由 | 当前状态 |
| --- | --- |
| `POST /comment/add` | 已有从控制器到 SQL 的写入逻辑 |
| `GET /comment/query` | 仅预留接口 |
| `POST /comment/delete` | 仅预留接口 |

这里展示的是代码结构与写入流程，尚未给出线上容量或压测结论。
