# 主题

主题存放在 `themes` 文件夹下

## toraConfig.js

`toraConfig.js` 为主题和插件的配置文件,`js`格式。

范例：
``` js
module.exports = {
  //声明主题
  type: "theme",

  //主题属性 默认从 package.json 读取
  name: "theme name",
  version: "1.0.0",
  description: "theme description"
  license: "GPL-2.0",
  keyworks: ["keyworks"],

  //入口文件 默认从 package.json 读取
  main: "index.js",
}
```

## 入口文件

暴露一个 `InjectionTheme(app)` 函数。

传入一个 `Tora` 对象 详见 [`Tora Object`](./ToraObject.md)。

``` ts
export function InjectionTheme(app:Tora) {
  // ...
}
```