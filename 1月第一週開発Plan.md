1/8之前需要做的（也就是1月要展示给客户的）

# 进度更新

**基本已完成。还有细节：1.databales样式。 2.时间的显示更友好一点。3.做一个footer 4.Homepage简单做一下**


# FAQ-質問に答える部分  !important

## 数据库变更
一个问题需要有多个回答。因为对应中的问题，可能会有多次回复。所以question和answer是one2many的关系。所以数据库要进行以下变更：

现在的faq table：

```
  `id` int NOT NULL AUTO_INCREMENT,
  `categoryid` int NOT NULL,
  `question` varchar(45) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci DEFAULT NULL,
  `answer` varchar(4000) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci DEFAULT NULL,
  `status` varchar(10) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci DEFAULT NULL,
  `view_count` int DEFAULT NULL,
  `creatorid` int DEFAULT NULL,
  `memo` varchar(45) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci DEFAULT NULL,
  `createdAt` datetime DEFAULT NULL,
  `updatedAt` datetime DEFAULT NULL,
  `title` varchar(45) CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci DEFAULT NULL,
```

要将answer删除。然后新建answer table，包括id， questionid， userid， time。。。
下图是swan桑画的示意图：
<img width="1140" alt="image" src="https://user-images.githubusercontent.com/119019683/210480122-748c6cf0-03d6-468f-81fb-4dfafe1670df.png">

## page画面变更

「対応中」と「解決済み」の質問は、显示回复。（每个问题可能有一个回复，也有可能有多次回复）

## 回答问题功能

在输入框前面增加select box选择faq的status。后点击更新按钮之后，js判断是否有更新。有的话向后端发送post。增加answer或者更新该faq的状态。
更新成功后有对话框提示


# 其他想在这周实现的比较重要的细节部分

## 数据库：

1. user的状态有时候是active有时候是Active。统一比较好。
2. 数据库中的数据改的真实一点（因为要给客户展示demo，数据需要正式一点。user name不要有神様这种。


## 前端：

1. 日语用词检查
2. 时间的显示很长，想变短一点


