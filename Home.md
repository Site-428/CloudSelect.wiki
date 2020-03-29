# 简介
本系统基于国科大CourseSelect计划二次开发而成，作为我院公用计算资源的预约系统使用。其为我院学习与实战平台三大平台之“生医计算”组成部分。

网址：[http://www.bmeonline.cn/cloudselect](https://seubmecloudselect.herokuapp.com/)

*CourseSelect地址：https://github.com/PENGZhaoqing/CourseSelect*

![image](http://share.bmeonline.cn/admin-and-development/CloudSelect/wikis/uploads/0c5a001be1f4e9591d3833860f27e78e/image.png)
# 基本功能
## 登录
点击右侧“登陆”，输入自己**东大邮箱**和密码即可登录。
![image](http://share.bmeonline.cn/admin-and-development/CloudSelect/wikis/uploads/8954b941533d928804736ff6857a6260/image.png)
## 修改个人信息
单击顶栏自己的用户名，在如下界面便可完善个人信息：
![image](http://share.bmeonline.cn/admin-and-development/CloudSelect/wikis/uploads/585944ad6b8dfdd1d08feb46d1935b6a/image.png)
## 查看通知
单击顶栏“通知”，跳出如下界面即可查看通知：
![image](http://share.bmeonline.cn/admin-and-development/CloudSelect/wikis/uploads/3846123c3a8725a360894f2800443c37/image.png)
# 角色
## 管理员
### 权限摘要（此限公开部分）
*  开放主机评估
*  发布通告

*若要联络管理员，在此项目处发布issue即可*

## 教师
### 权限摘要
*  创建/编辑/开通/关闭/删除云主机信息
*  给使用云主机的学生打信用分
*  查看学生对云主机的评价、学生预约云主机的可视化报表

教师顶栏如下：
![image](http://share.bmeonline.cn/admin-and-development/CloudSelect/wikis/uploads/505338835f5f61557a8406eb360ba8c8/image.png)
“主机管理”页面如下：
![image](http://share.bmeonline.cn/admin-and-development/CloudSelect/wikis/uploads/9f6043dff215715173b7f0f0f89da264/image.png)
创建/编辑云主机如下图所示:
![image](http://share.bmeonline.cn/admin-and-development/CloudSelect/wikis/uploads/3d5a2f2d930b2b36ec4666eba6ba9fd5/image.png)

*注：诸如IP地址这类易变动信息不建议写入信息列表，最好另行及时提供给预约学生。开放时间严格按样例格式，括号用英文，分11个时段，具体时段安排将于近期公布。*

“信用管理”页面如下，在相应行后输入信用变更并点击“提交”即可更改信用。
![image](http://share.bmeonline.cn/admin-and-development/CloudSelect/wikis/uploads/dbf4e8b1653f32d387fe962507b0756a/image.png)

*具体打分机制和相应奖惩规则由各教师自行决定。*

“评估结果”页面如下，可在此查看预约情况和对云主机的评价。
![image](http://share.bmeonline.cn/admin-and-development/CloudSelect/wikis/uploads/6cc6dafa95a1a4dde2cdb19befbf7dab/image.png)
![image](http://share.bmeonline.cn/admin-and-development/CloudSelect/wikis/uploads/b70c0730e9429265b5904fdafc09f95e/image.png)
## 学生
### 权限摘要
*  预约/退约云主机、申请访客
*  查看预约信息、信用日志
*  评估主机

学生顶栏如下：
![image](http://share.bmeonline.cn/admin-and-development/CloudSelect/wikis/uploads/e1c1aa20ba908cf80072e7fab7cdfe65/image.png)
“预约主机”可查询、查看平台上可预约主机列表，点击“预约主机”即可成功预约：
![image](http://share.bmeonline.cn/admin-and-development/CloudSelect/wikis/uploads/5c3e3b871f44302ab6699b2eee972da6/image.png)
如果云主机连接数已满，亦可通过“申请访客”途径**电邮**负责老师：
![image](http://share.bmeonline.cn/admin-and-development/CloudSelect/wikis/uploads/97b5144a8fb24d0fe4dfef0b5102d857/image.png)
![image](http://share.bmeonline.cn/admin-and-development/CloudSelect/wikis/uploads/de4f5d2a6ceee54365f82f425d0994a2/image.png)

“已约主机”可查看已约云主机相关连接信息以供使用，或取消预约：
![image](http://share.bmeonline.cn/admin-and-development/CloudSelect/wikis/uploads/b24743ba1c03ebed6817c5bedb91377f/image.png)
“个人预约时间表”可视化预约时间：
![image](http://share.bmeonline.cn/admin-and-development/CloudSelect/wikis/uploads/a7c29c7882311d0cc95051b3634078c3/image.png)
“信用日志”，查看自己信用变更。
“主机评估”，点击“评估”进入评估页面。
![image](http://share.bmeonline.cn/admin-and-development/CloudSelect/wikis/uploads/0ec29300d4903f18bb75d4ca6ed921cb/image.png)
![image](http://share.bmeonline.cn/admin-and-development/CloudSelect/wikis/uploads/f71a60ba60ab826396402dd6e23d7872/image.png)
# 附录
*  文档作者、开发、项目经理：祝云篪
