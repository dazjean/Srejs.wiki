- Umajs-vue-ssr适配
- 自定义webpack配置规则优化
- 服务端渲染动态部署支持，web页面组件更改无需node重启
- [x] 开发环境打包优化,开发模式SSR构建忽略本地和node_modules减少服务端bundle体积 `v0.1.0`
- [x] 页面文档头部信息title,keywords description支持默认从initProps中读取 by `v0.1.0`
- [x] 支持基于ES Module模块的tree shaking，在使用andt loash时可优化删除无用代码 `v0.1.0`
- [x] 默认开启`core-js`低版本浏览器兼容  polyfill会注入到客户端bundle中 

- react-router-dom公共包提取失败修复