# 做了什么

1. 之前在编辑界面等二级页面，sidebar的相关item不会active高亮。已修复。
2. 修改User信息时，Status会被传为“active”，其实应该是Active，已修复。
3. 掲示板管理界面外观
4. FAQ解答例外观

# 发现的问题

1. tinymce会自动添加tag，前端datatables显示的时候应该用jquery去掉。
2. 切换选项卡的时候，datatables的样式有变化