# CACTV - 专业在线视频搜索与观看平台

<div align="center">
  <img src="image/cactv-logo.svg" alt="CACTV Logo" width="120">
  <br>
  <p><strong>专业视频搜索，畅享精彩内容</strong></p>
</div>

---

CACTV 是一个专业的在线视频搜索与观看平台，提供来自多个视频源的内容搜索与播放服务。无需注册，即开即用，支持多种设备访问。项目结合了前端技术和后端代理功能，可部署在支持服务端功能的各类网站托管服务上。

## ✨ 主要特性

- 🎬 **多源搜索**: 支持多个视频API接口，内容丰富
- 🚀 **快速响应**: 优化的搜索算法，快速返回结果  
- 📱 **响应式设计**: 完美适配手机、平板、电脑等设备
- 🎨 **Netflix风格界面**: 现代化的用户界面设计
- 🔒 **隐私保护**: 不收集用户数据，保护隐私安全
- ⚡ **轻量级**: 无需注册，即开即用

## 🚀 快速部署

选择以下任一平台，点击一键部署按钮，即可快速创建自己的 CACTV 实例：

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2FCACTV%2FCACTV)
[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/CACTV/CACTV)
[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/CACTV/CACTV)

## 🛠️ 本地开发

### 环境要求

- Node.js 18+ 
- npm 或 yarn

### 安装步骤

```bash
# 克隆项目
git clone https://github.com/CACTV/CACTV.git
cd CACTV

# 安装依赖
npm install

# 设置环境变量
cp .env.example .env
# 编辑 .env 文件，设置必要的配置

# 启动开发服务器
npm run dev
```

### 环境变量配置

在 `.env` 文件中配置以下变量：

```env
# 必需：访问密码（用于保护站点安全）
PASSWORD=your_secure_password

# 可选：自定义端口（默认3000）
PORT=3000

# 可选：API配置
API_TIMEOUT=10000
```

## 🐳 Docker 部署

### 使用 Docker 运行

```bash
docker run -d \
  --name cactv \
  -p 3000:3000 \
  -e PASSWORD=your_secure_password \
  cactv/cactv:latest
```

### 使用 Docker Compose

```yaml
version: '3.8'
services:
  cactv:
    image: cactv/cactv:latest
    container_name: cactv
    ports:
      - "3000:3000"
    environment:
      - PASSWORD=your_secure_password
    restart: unless-stopped
```

启动 CACTV：

```bash
docker-compose up -d
```

## 📖 使用说明

### 基本功能

1. **视频搜索**: 在首页搜索框输入关键词，支持电影、电视剧等内容搜索
2. **在线播放**: 点击搜索结果即可在线观看视频
3. **播放控制**: 支持全屏、音量调节、进度控制等基本播放功能
4. **观看历史**: 自动记录观看历史，方便继续观看

### 高级功能

- **自定义API**: 支持添加自定义视频API接口
- **播放器设置**: 可调节播放器参数和偏好设置
- **快捷键支持**: 支持键盘快捷键操作播放器

### API 接口格式

CACTV 支持标准的苹果 CMS V10 API 格式。添加自定义 API 时需遵循以下格式：

```
https://your-api-domain.com/api.php/provide/vod/
```

API 返回数据应符合以下 JSON 结构：

```json
{
  "code": 1,
  "msg": "数据列表",
  "page": 1,
  "pagecount": 10,
  "limit": "20",
  "total": 200,
  "list": [
    {
      "vod_id": 1,
      "vod_name": "视频标题",
      "vod_pic": "封面图片URL",
      "vod_remarks": "更新状态",
      "vod_play_url": "播放地址"
    }
  ]
}
```

## ⚖️ 免责声明

CACTV 仅作为视频搜索工具，不存储、上传或分发任何视频内容。所有视频均来自第三方 API 接口提供的搜索结果。如有侵权内容，请联系相应的内容提供方。

## 📄 开源协议

本项目采用 [Apache 2.0](LICENSE) 开源协议。

---

<div align="center">
  <p>如果这个项目对您有帮助，请给我们一个 ⭐</p>
  <p>© 2025 CACTV Team. All rights reserved.</p>
</div>