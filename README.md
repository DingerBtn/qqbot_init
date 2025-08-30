# 项目介绍
一个开箱即用qq机器人的模板，方便快捷。

本项目架构和代码参考自 [SanYeCao-bot](https://github.com/ClovertaTheTrilobita/SanYeCao-bot)，非常感谢原作者开源。
~~不过原项目已经不更新了（nonebot果然还是比qq-botpy更好用啊qwq）~~

# 使用方法
从qq开放平台获取 `appid` 和 `secret` 后，`填入config.yaml` 中。
然后，只需要编写 `plugins` 中的模块并稍微编辑一下 `client.MyClient.on_group_at_message_create` 即可