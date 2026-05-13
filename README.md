# TimeCapsule Campus (时光胶囊·校园)

基于地理位置与时间触发的校园记忆数字化平台。

大学生可以将文字、图片、音频等内容封装为"时光胶囊"，绑定到校园的特定位置，并设置解锁条件（位置到达、密码、时间等），让校园记忆以更具仪式感的方式被开启和分享。

## 技术栈

| 层级 | 技术 |
|---|---|
| 前端 | Vue 3 (Composition API) + Vue Router 4 + Pinia + Vite |
| 地图 | 高德地图 JS API (@vuemap/vue-amap) |
| 后端 | Python FastAPI + SQLAlchemy 2.0 + MySQL 8.0 + Redis |
| 部署 | Docker Compose + GitLab CI |

## 功能概览

- **时光胶囊 CRUD** — 创建/编辑/删除胶囊，支持图文、音频附件
- **多模式浏览** — 地图模式、时间线模式、标签分类、附近探索
- **条件解锁** — 位置到达解锁、密码解锁、定时解锁、好友可见
- **社交系统** — 好友管理、点赞、评论（嵌套）、收藏、举报
- **校园活动** — 活动创建发布、学生报名注册
- **管理中心** — 仪表盘、胶囊审核、举报处理
- **PWA 支持** — 可离线缓存，类原生体验

## 快速开始

### 后端

```bash
cd backend
conda env create -f environment.yml
conda activate timecapsule
docker compose up --build -d
```

### 前端

```bash
cd frontend
npm install
npm run serve
```

前端默认运行在 `http://localhost:8080`，API 请求代理到后端 `http://localhost:8000`。

## 项目结构

```
timecapsule/
├── backend/          # FastAPI 后端
│   ├── app/
│   │   ├── api/v1/   # API 路由
│   │   ├── services/ # 业务逻辑
│   │   ├── model/    # Pydantic 数据模型
│   │   └── database/ # 数据库 ORM
│   └── docker-compose.yml
├── frontend/         # Vue 3 前端
│   ├── src/
│   │   ├── views/    # 页面
│   │   ├── components/ # 组件
│   │   ├── store/    # Pinia 状态管理
│   │   └── api/      # API 请求模块
└── .gitlab-ci.yml    # CI/CD 流水线
```
