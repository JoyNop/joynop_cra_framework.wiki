`JOYNOP_CRA_FREAMEWORK`是基于`CREATE REACT APP`结合`ANTD`的实际应用

支持eject，但不建议eject，通过`customize-cra`扩展`WebPack`,可以保证`react-scripts`的稳定性

不会因某些支持库版本问题影响整个项目，可以顺利升级`react-scripts`


## 扩展Webpack

可通过目录下`config-overrides.js`对webpack进行扩展

## eject 

```bash
yarn eject
```

通过`eject`释放`cra`的全部配置，您可以发挥您的想象力，打造一款属于自己的起始框架