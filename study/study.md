1. 阅读并理解 batch_update_users.py 代码逻辑
2. 使用 mock data 模拟运行更新,用假 API Token 和假 CSV 文件
3. 本地实现 mock FastAPI 来模拟 /v2/members/{id} 接口
4. 修改这个脚本添加 dry-run 模式,用 --dry-run 参数打印结果不真正调用 API