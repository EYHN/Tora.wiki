# Tora Object

Tora Object 是 Tora 和 插件主题交互的接口。

Tora Object 是单例的，插件和主题可以写入的对象。

``` ts
// 继承自 event.EventEmitter
class Tora extends EventEmitter {
  // Tora 版本
  readonly version: string;
  // site 对象 站点信息（名称&网站）
  site: ToraSite;
  // 用户模型
  user: userModel;
  // 文章模型
  post: postModel;
  // 控制路由
  router: ToraRouter;
  // web 服务器，用于添加中间件
  server: Express;
  // 数据库，直接访问数据库，添加数据类型等
  Database: mongoose;
  // 静态资源管理
  static: StaticResources;
  // 管理设置 读取设置 添加配置项等
  option: OptionInterface;
  // 添加 json api
  RESTfulApi: RESTfulApi
}
```

几乎所有功能都可以做成插件。利用 EventEmitter 事件触发。通过 Tora 对象实现插件之间通讯。