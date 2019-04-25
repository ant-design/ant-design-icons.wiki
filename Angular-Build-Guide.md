由于 Angular 需要支持摇树优化和动态加载，因此有单独的打包工具链。

## 构建方法

进入 packages/icons-angular 目录并安装依赖后，执行 `npm run generate && npm run build:lib` 即可。

## 添加 icon

在 packages/icons/svg 里添加新的 icon 之后，重新运行上面的命令即可。