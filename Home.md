# Welcome to the RAINY-DICE wiki!
## Rainy Dice 文档
插件入口为main下的Class Event
当前数据存储实现为sqlite 其中：
bot_conf表格全部为机器人的基本信息，以键值对形式存储（有一格JSON为所有需要列表的其他信息）<br>
GROUP_CONF 为群组信息总表，包含群名称，群主，bot在群中开启状态，群聊房规等群聊信息，主键为（平台、ID）<br>
USER_CONF 为用户信息总表，包含用户名称，用户开启的人物卡ID，用户投掷历史（预留）等一系列用户信息，**不包含人物卡！**<br>
user_[平台id]_[uid] 为单个用户的信息表，其中为人物卡卡id，人物卡名称，人物卡内容（JSON）<br>

_预计log实现：group_[platform]_[id] 存储所有该群的发言信息 / message 统一存储所有群组的发言信息_