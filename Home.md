使用WPFUI框架编写的TDengine数据库迁移可视化工具。
TDengine 版本： 3.0.2.5    NetCore版本：Net8.0。
# 界面效果图
<img width="1386" height="893" alt="mainwindow" src="https://github.com/user-attachments/assets/3e3f3c43-54de-48fd-8d0f-8eb055a24062" />
# 功能清单：
* 支持灵活配置目标数据库参数，支持一键创建数据、删除数据库、清空目标数据库表数据；
* 支持迁移原数据表结构到目标数据库表结构；
* 支持迁移数据库数据，按子表结构进行迁移；
* 支持终止迁移，终止迁移之后数据不完整，如需要完整数据结构，需要先进行“清空表数据”，再进行迁移；
* 支持设置批量执行的sql语句长度（Batch Size）,如果表列数较少，可以将值设置大些，否则设置小些;