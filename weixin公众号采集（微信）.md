# mpScraper

* 微信公众号文章采集,此工具仅用做微信公众号的采集技术学习研究...
* 本软件数据存储都在用户本地data/目录，你放心使用.

## 双击app.exe 即可启动本地的公众号采集应用
* . 1如果应用启动失败可以手动点击 ca-cert.p12 安装代理https证书
* . 2如果看到界面http server{ http://127.0.0.1:8081 } 说明服务正常启动,可以直接浏览器打开访问地址
* . 3访问地址之后输入账号密码即可,启动界面会展示,例如:

<img src="https://github.com/user-attachments/assets/4662a1ac-02a5-4597-96cb-82c63ef32008" />
![服务启动](https://github.com/user-attachments/assets/4662a1ac-02a5-4597-96cb-82c63ef32008)


## 提取要采集的公众号文章
* . 1打开PC微信,然后访问你想要采集的公众号,随便选中一篇文章,打开之后手动刷新一下微信内置的浏览器
* . 2查看http://127.0.0.1:8081/#/mp-user 这个界面正常就会出现公众号信息
* . 3公众号管理TAB即可继续操作增量/全量/自定义时间段采集工作
* . 4文章采集完之后就可以查看公众号文章TAB,那边可以设置后续的详情/转赞评等采集任务

<img src="https://github.com/user-attachments/assets/75f1225f-c7ee-4455-9547-6bdba4de8d5a" />
![公众号管理](https://github.com/user-attachments/assets/75f1225f-c7ee-4455-9547-6bdba4de8d5a)

## 如果知道公众号名称可以在登录订阅号的前提下，手动批量导入要采集的公众号
* . 3.1导入之后复制公众号链接,微信内打开链接随便选择一篇文章,微信内置浏览器会打开文章然后手动刷新
* . 3.2看到公众号管理TAb心跳状态是可用代表当前这个公众号可以发起采集了
* . 3.3如果过期可以点击续期按钮,这个公众号将会自动执行一些自动化RPA流程自动续期,状态会变成可用

<img src="https://github.com/user-attachments/assets/52dbe06d-2444-4a99-a91a-9844fe4df23d" />
![文章管理](https://github.com/user-attachments/assets/52dbe06d-2444-4a99-a91a-9844fe4df23d)

## 任务管理tab可以查看历史采集操作记录

<img src="https://github.com/user-attachments/assets/ba0b87dc-4df3-4264-b507-e22fed1a631a" />
![任务管理](https://github.com/user-attachments/assets/ba0b87dc-4df3-4264-b507-e22fed1a631a)

## 中台分析查看当前系统配置和统计
* . 5.1上部分查看当前系统的运行情况,下部分数系统的配置
* . 5.2如果不采集了可以点击关闭代理,这样就与微信PC彻底断联,要使用请务必开启代理服务
* . 5.3签名默认有效期1个小时,如果需要继续使用请联系QQ

<img src="https://github.com/user-attachments/assets/307c1074-4750-4230-8dfd-fd5c0c6f925f" />
![任务管理](https://github.com/user-attachments/assets/307c1074-4750-4230-8dfd-fd5c0c6f925f)

⚠️ 重要声明（Disclaimer）

本软件（以下简称“本工具”）仅供学习、研究及合法合规的数据采集用途开发。



