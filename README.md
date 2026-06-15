# 企业信息查询系统

## 项目描述

这是一个企业信息查询网页应用，允许用户通过输入企业名称，快速查询该企业在爱企查网站上的公示信息，包括：

- 👤 **法定代表人** - 企业的法定代表人名称
- 📞 **公示联系电话** - 企业的官方联系电话
- 🏢 **注册地址** - 企业的注册地址
- 🆔 **统一社会信用代码** - 企业的信用代码
- 📅 **成立日期** - 企业成立的时间
- 📋 **经营范围** - 企业的业务经营范围
- ✅ **企业状态** - 企业当前的运营状态

## 功能特性

✨ **快速查询** - 输入企业名称即可快速获取信息
🎨 **现代UI** - 美观的响应式用户界面
⚡ **实时反馈** - 加载状态和错误提示
📱 **移动适配** - 完全支持移动设备访问

## 技术栈

### 前端
- HTML5
- CSS3（含响应式设计）
- Vanilla JavaScript（ES6+）

### 后端
- Node.js
- Express.js
- Axios（HTTP请求）
- Cheerio（HTML解析）

## 安装指南

### 前置要求
- Node.js 12.0 或更高版本
- npm 或 yarn

### 安装步骤

```bash
# 1. 克隆仓库
git clone https://github.com/sydsrLixiaoxu2026/test1.git
cd test1

# 2. 安装依赖
npm install

# 3. 配置环境变量
cp .env.example .env
# 编辑 .env 文件，填入必要的配置

# 4. 启动服务器
npm start

# 开发模式（自动重启）
npm run dev
```

## 使用方法

1. 打开浏览器访问 `http://localhost:3000/index.html`
2. 在搜索框中输入企业名称，例如：`北京小桔新能源汽车科技有限公司`
3. 点击"查询"按钮或按 Enter 键
4. 等待查询结果显示，页面会自动滚动到结果区域
5. 查看企业的详细公示信息

## 文件结构

```
test1/
├── index.html          # 主页面 - 用户界面
├── style.css           # 样式文件 - 页面美化
├── script.js           # 前端脚本 - 交互逻辑
├── server.js           # 后端服务器 - API处理
├── package.json        # 项目配置 - 依赖管理
├── .env.example        # 环境变量示例
└── README.md           # 项目文档（本文件）
```

## API 端点

### 查询企业信息

**请求**
```
POST /api/query
Content-Type: application/json

{
  "companyName": "北京小桔新能源汽车科技有限公司"
}
```

**响应成功**
```json
{
  "success": true,
  "data": {
    "companyName": "北京小桔新能源汽车科技有限公司",
    "legalPerson": "程维",
    "phone": "010-12345678",
    "address": "北京市朝阳区某某街道1号",
    "creditCode": "91110105MA00123456",
    "foundDate": "2015-01-01",
    "business": "新能源汽车技术开发、销售...",
    "status": "开业"
  }
}
```

**响应失败**
```json
{
  "success": false,
  "message": "未找到该企业信息，请检查企业名称是否正确"
}
```

## 配置说明

在 `.env` 文件中配置以下选项：

```env
PORT=3000                           # 服务器端口
AIQICHA_API_KEY=your_api_key       # 爱企查API密钥（如需要）
AIQICHA_BASE_URL=https://aiqicha.baidu.com/  # 爱企查基础URL
LOG_LEVEL=info                      # 日志级别
```

## 注意事项

⚠️ **重要提示**

1. **爬虫合规性**：本项目仅供学习和研究使用，使用爬虫时请遵守爱企查的使用条款和robots.txt
2. **速率限制**：建议添加请求延迟，避免频繁请求被封IP
3. **数据准确性**：获取的数据仅供参考，请以官方渠道发布的信息为准
4. **API密钥**：如使用官方API，请在 `.env` 中配置正确的API密钥

## 扩展功能建议

- 🗄️ 数据缓存 - 使用Redis存储查询结果
- 📊 查询历史 - 保存用户查询记录
- 🔐 用户认证 - 添加用户登录功能
- 📈 数据分析 - 展示企业关键数据指标
- 🔔 信息更新提醒 - 企业信息变更时通知
- 📥 数据导出 - 支持导出为Excel、PDF等格式

## 常见问题

**Q: 如何获取爱企查API密钥？**
A: 访问爱企查官网，查看其API文档或联系客服获取开发者密钥。

**Q: 查询不到企业信息怎么办？**
A: 
- 检查企业名称是否完全正确
- 确认企业是否已在爱企查网站上注册
- 尝试只使用企业名称的关键词查询

**Q: 如何处理请求超时？**
A: 在 `server.js` 中调整 axios 的 timeout 参数。

## 许可证

MIT License - 详见 LICENSE 文件

## 联系方式

如有问题或建议，欢迎提交 Issue 或 Pull Request。

---

**最后更新**：2026年6月
**维护者**：sydsrLixiaoxu2026
