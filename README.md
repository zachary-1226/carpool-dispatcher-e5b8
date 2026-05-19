# 智能拼车出行调度平台 (Carpool Dispatcher)

这是一个轻量级、高效且环保的智能拼车出行调度平台，旨在帮助用户快速发布拼车行程、搜索匹配路线以及管理出行订单。

## 快速启动

### 后端服务启动

1. 确保已安装 Python 3.8+ 及依赖：
   ```bash
   pip install -r requirements.txt
   ```

2. 运行数据库迁移并启动服务端：
   ```bash
   python carpool_dispatcher.py migrate
   python carpool_dispatcher.py runserver
   ```

### 前端客户端运行

可以直接在浏览器中打开 `frontend/index.html` 访问拼车出行调度平台。
