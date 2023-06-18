## 使用代理，已clash为例其他的自行测试

### 1. 开启clash的局域网访问
<img width="870" alt="image" src="https://github.com/a616567126/GPT-WEB-JAVA/assets/43660702/c939927c-e2c6-4938-b58d-83e129c216de">

### 2. 查看/修改端口
<img width="684" alt="image" src="https://github.com/a616567126/GPT-WEB-JAVA/assets/43660702/249bdd66-f4b6-45d9-85b9-37f7c1307178">

### 3. 配置对应
字段|数据库|对应字段
-|:-:|-:
127.0.0.1（本机其他地址自行修改）|sys_config|proxy_ip
7890（默认端口其他自行修改）|sys_config| proxy_port
1（开启代理）|sys_config| is_open_proxy

