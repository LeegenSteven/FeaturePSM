# Password Strength Meter (PSM) 

基于深度学习的实时密码强度检测插件

## 📋 项目概述

PSM 是一个可扩展的密码强度评估系统，由以下两部分组成：

1. **Python 后端服务** - 加载训练好的 GRU-IRL 模型，提供密码强度评估 API
2. **浏览器扩展** - 检测网页中的密码输入框，实时显示密码强度

### 强度分级

| 等级 | 猜测次数 (log₁₀) | 标签       | 颜色     |
| ---- | ---------------- | ---------- | -------- |
| 1    | 0 - 3            | 弱等口令   | 🟢 绿色   |
| 2    | 3 - 6            | 弱中等口令 | 🟡 黄色   |
| 3    | 6 - 9            | 中等口令   | 🟠 浅橘色 |
| 4    | 9 - 12           | 中强等口令 | 🟠 橘色   |
| 5    | 12 - 15          | 强等口令   | 🔴 红色   |

## 🚀 快速开始

### 1. 启动后端服务

```bash
cd backend

# 安装依赖
pip install -r requirements.txt

# 使用训练好的模型启动服务
python app.py --model /path/to/your/model.pt --port 5000

# 或者不带模型启动（使用默认评估逻辑）
python app.py --port 5000
```

### 2. 安装浏览器扩展

#### Chrome / Edge:

1. 打开 `chrome://extensions/` 或 `edge://extensions/`
2. 启用 "开发者模式"
3. 点击 "加载已解压的扩展"
4. 选择 `browser-extension` 文件夹

#### Firefox:

1. 打开 `about:debugging#/runtime/this-firefox`
2. 点击 "临时载入附加组件"
3. 选择 `browser-extension/manifest.json`

### 3. 使用

- 访问任何带有密码输入框的网页
- 在密码框中输入内容
- 查看输入框下方的强度指示器

## 📁 项目结构

```
psm-plugin/
├── backend/                      # Python 后端服务
│   ├── app.py                   # Flask API 服务器
│   ├── password_evaluator.py    # 密码评估核心模块
│   └── requirements.txt         # Python 依赖
│
├── browser-extension/           # 浏览器扩展
│   ├── manifest.json           # 扩展配置
│   ├── background.js           # 后台服务脚本
│   ├── content.js              # 内容脚本
│   ├── popup.html/js           # 弹出窗口
│   ├── options.html            # 选项页面
│   ├── icons/                  # 扩展图标
│   └── styles/                 # CSS 样式
│
├── models/                      # 模型文件目录
│   └── README.md               # 模型使用说明
│
└── README.md                    # 本文档
```

## 🔧 配置

### 后端配置

命令行参数：

```bash
python app.py \
    --model /path/to/model.pt \  # 模型文件路径
    --host 0.0.0.0 \             # 监听地址
    --port 5000 \                # 监听端口
    --debug                       # 开启调试模式
```

### 扩展配置

在扩展选项页面可以配置：

- **API 服务器地址**: 默认 `http://localhost:5000`
- **启用/禁用扩展**: 控制是否检测密码输入框
- **显示强度指示器**: 控制是否显示强度条

## 📡 API 文档

### 健康检查

```http
GET /health
```

响应：

```json
{
    "status": "healthy",
    "model_loaded": true,
    "timestamp": 1234567890.123
}
```

### 评估单个密码

```http
POST /api/v1/evaluate
Content-Type: application/json

{
    "password": "your_password_here"
}
```

响应：

```json
{
    "success": true,
    "data": {
        "password_length": 8,
        "log10_guesses": 5.5,
        "estimated_guesses": "3.16e+05",
        "strength_level": 2,
        "strength_label": "弱中等口令",
        "color": "yellow",
        "color_hex": "#eab308",
        "percentage": 36.7,
        "feedback": ["建议添加特殊字符", "建议增加密码长度"]
    }
}
```

### 批量评估

```http
POST /api/v1/evaluate/batch
Content-Type: application/json

{
    "passwords": ["password1", "password2", "password3"]
}
```

### 获取强度等级配置

```http
GET /api/v1/strength-levels
```

## 🔌 扩展接口

### 添加自定义评估规则

在 `password_evaluator.py` 中，可以通过继承 `PasswordStrengthEvaluator` 类来添加自定义规则：

```python
class CustomEvaluator(PasswordStrengthEvaluator):
    def generate_feedback(self, password, strength):
        feedback = super().generate_feedback(password, strength)
        
        # 添加自定义规则
        if 'company_name' in password.lower():
            feedback.append('避免使用公司名称')
        
        return feedback
```

### 集成其他模型

要使用不同的模型架构，需要：

1. 创建新的模型类（实现 `get_log_prob` 方法）
2. 在 `PasswordStrengthEvaluator` 中替换模型

```python
class TransformerGenerator(nn.Module):
    def get_log_prob(self, x):
        # 实现你的模型逻辑
        pass

# 使用自定义模型
evaluator = PasswordStrengthEvaluator()
evaluator.model = TransformerGenerator(...)
evaluator.load_model('transformer_model.pt')
```

## 🔒 安全说明

1. **密码不会被存储**: 所有密码评估在内存中进行，评估后立即丢弃
2. **本地部署**: 建议将后端服务部署在本地或私有网络
3. **HTTPS**: 生产环境建议使用 HTTPS
4. **请求限流**: 内置简单的请求限流机制

## 📦 部署

### Docker 部署

```dockerfile
FROM python:3.10-slim

WORKDIR /app
COPY backend/ .
RUN pip install -r requirements.txt

EXPOSE 5000
CMD ["python", "app.py", "--host", "0.0.0.0", "--port", "5000"]
```

```bash
docker build -t psm-backend .
docker run -p 5000:5000 -v /path/to/model:/app/model psm-backend \
    python app.py --model /app/model/best_model.pt
```

### 生产环境

使用 Gunicorn：

```bash
gunicorn -w 4 -b 0.0.0.0:5000 app:app
```

## 🐛 故障排除

### 常见问题

**Q: 扩展显示 "离线模式"**

A: 检查后端服务是否运行，以及扩展设置中的 API 地址是否正确。

**Q: 评估结果不准确**

A: 确保加载了训练好的模型文件。未加载模型时使用的是简化的本地评估。

**Q: 密码输入框未被检测**

A: 某些网站使用非标准的输入框实现。可以在内容脚本中添加额外的检测规则。

## 📄 许可证

MIT License

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

---

**注意**: 本项目仅供学术研究和安全评估使用。请勿用于未经授权的密码攻击。
