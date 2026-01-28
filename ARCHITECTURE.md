# BeikeShop 项目架构分析

BeikeShop 是一个基于 **Laravel 10** 和 **Vue.js** 构建的现代化开源电商系统。它采用了 **领域驱动设计 (DDD)** 的思想，将核心业务逻辑从标准的 Laravel 结构中分离出来，存放在 `beike/` 目录下。

## 1. 核心目录结构概览

```text
/
├── app/                  # Laravel 标准应用目录 (主要保留中间件、Console、Exceptions 等基础功能)
├── beike/                # 【核心】BeikeShop 的核心业务逻辑 (命名空间 Beike\)
│   ├── Admin/            # 后台管理模块 (控制器、路由、服务)
│   ├── Shop/             # 前台商城模块 (控制器、路由、服务)
│   ├── Models/           # 统一的数据模型 (Product, Order, Customer 等)
│   ├── Services/         # 业务服务层
│   └── Repositories/     # 数据仓库层
├── config/               # 全局配置文件
├── database/             # 数据库迁移 (Migrations) 和种子数据 (Seeders)
├── plugins/              # 插件和第三方主题存放目录 (支持热插拔)
├── public/               # Web 根目录 (编译后的资源、上传的文件)
├── resources/            # 前端源码
│   ├── beike/admin/      # 后台 JS/SCSS 源码
│   ├── beike/admin/views # 【重要】后台 Blade 视图模板
│   ├── beike/shop/       # 前台 JS/SCSS 源码
│   └── lang/             # 多语言包
├── themes/               # 【重要】前台主题目录 (Blade 模板)
│   └── default/          # 默认主题
└── webpack.mix.js        # 前端构建配置 (Laravel Mix)
```

## 2. 关键模块位置

### 🛒 业务逻辑 (Controller & Model)
所有的核心业务代码都在 `beike/` 目录下，而不是 `app/`。

*   **后台控制器**: `beike/Admin/Http/Controllers/`
    *   *例如：商品管理在 `ProductController.php`*
    *   *例如：订单管理在 `OrderController.php`*
*   **前台控制器**: `beike/Shop/Http/Controllers/`
    *   *例如：购物车逻辑在 `CartController.php`*
    *   *例如：结账逻辑在 `CheckoutController.php`*
*   **数据模型**: `beike/Models/`
    *   *例如：`Product.php` (商品), `Order.php` (订单), `Customer.php` (客户)*
*   **路由定义**:
    *   **后台**: `beike/Admin/Routes/admin.php`
    *   **前台**: `beike/Shop/Routes/shop.php`

### 🎨 视图与前端资源 (Views & Assets)
后台和前台的视图存放位置不同，请注意区分：

*   **后台管理面板 (Admin)**:
    *   **Blade 模板**: `resources/beike/admin/views/` (例如 `pages/products/index.blade.php`)
    *   **样式/脚本**: `resources/beike/admin/css` 和 `js`
*   **前台商城 (Shop)**:
    *   **Blade 模板**: `themes/default/` (例如 `home.blade.php`, `product.blade.php`)
    *   **样式/脚本**: `resources/beike/shop/default/`
*   **构建工具**: 项目使用 `Laravel Mix`。修改 JS/SCSS 后，需要运行 `npm run dev` 或 `npm run watch` 进行编译。

## 3. 技术栈总结

*   **后端**: PHP 8.1+, Laravel 10
    *   **权限管理**: Spatie Laravel Permission
    *   **支付网关**: PayPal, Stripe, WeChat Pay
    *   **API**: JWT Auth
*   **前端**:
    *   **框架**: Vue.js (混合使用，非纯 SPA), Bootstrap 5
    *   **CSS 预处理**: Sass
    *   **构建**: Webpack (Laravel Mix)

## 4. 开发快速上手指南

1.  **修改后台页面**:
    *   找到对应的控制器 `beike/Admin/Http/Controllers/...`。
    *   查看它返回的视图 (通常是 `view('admin::pages...')`)。
    *   在 `resources/beike/admin/views/pages/` 下找到对应的 blade 文件进行修改。

2.  **修改前台页面**:
    *   直接去 `themes/default/` 目录下修改对应的 blade 文件。
    *   如果是修改样式，建议在 `resources/beike/shop/default/css/app.scss` 中修改，然后运行编译命令。

3.  **增加新功能**:
    *   建议遵循项目的 DDD 结构，在 `beike/Services` 中编写业务逻辑，在 `beike/Repositories` 中处理数据查询，然后在 Controller 中调用。

4.  **插件开发**:
    *   利用 `plugins/` 目录开发独立功能的插件，这是官方推荐的扩展方式，避免直接修改核心代码导致升级困难。
