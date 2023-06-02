## discord 添加机器人

### 1. 创建应用

https://discord.com/developers/applications

![image](https://github.com/a616567126/GPT-WEB-JAVA/assets/43660702/74075cfa-116c-49a6-ae4d-9884b4cc3b02)
![image](https://github.com/a616567126/GPT-WEB-JAVA/assets/43660702/ea416508-b0f9-4acf-8b65-8529f98e4171)


### 2. 获取机器人Token
![image](https://github.com/a616567126/GPT-WEB-JAVA/assets/43660702/24fa43c3-da72-490e-b35c-a529b9e80542)

刷新token后显示，即机器人Token，后续配置到 `mj.discord.bot-token`

### 3. 机器人授权
![image](https://github.com/a616567126/GPT-WEB-JAVA/assets/43660702/fc6f9f62-c1be-44cf-b855-ef2b62e7cf0f)

如图勾选后，打开url进行授权

![image](https://github.com/a616567126/GPT-WEB-JAVA/assets/43660702/69e61d7c-2068-4aad-bbe8-1e8ff3b05e06)

选择Midjourney Bot所在的服务器

![image](https://github.com/a616567126/GPT-WEB-JAVA/assets/43660702/92931bb0-4e5d-46c3-9dd5-da1a50e6f06d)

![image](https://github.com/a616567126/GPT-WEB-JAVA/assets/43660702/b826a178-8aaa-49eb-90a2-7d522eeea3ba)

勾上这两个选项，点击 `Save Changes`

### 4. 获取用户Token
进入频道，打开network随便发个消息，这里的 authorization 即用户Token，后续设置到 `mj.discord.user-token`

![image](https://github.com/a616567126/GPT-WEB-JAVA/assets/43660702/09158c18-323b-405f-a2a9-c347719028c1)

### 5. 获取服务器ID、频道ID

频道的url里取出 服务器ID、频道ID，后续设置到配置项
![image](https://github.com/a616567126/GPT-WEB-JAVA/assets/43660702/efba529f-0c86-4ada-8ed1-023df83df711)

### 6. 检查机器人
在频道中确认是否存在mj机器人和新创建的机器人，注意mj机器人名称为"Midjourney Bot"，不一致时需要改启动参数 `mj.discord.mj-bot-name`

![image](https://github.com/a616567126/GPT-WEB-JAVA/assets/43660702/78d23463-267a-4a1c-8d54-3ead082dd3e6)

若不存在，把 MidJourney Bot 邀请到要让它作图的频道， 把自己的 bot 也拉到 MidJourney Bot 所在的频道

Edit Channel -> Permissions -> Add Members or roles；Member下面选中bot名字，按 Done 按钮