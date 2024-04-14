# 开发指南
BoatFly采用了BootLoader + Application的启动方式，由BootLoader解压Application,再由BL启动Application<br />
BootLoader是另一个项目，你可以在主页找到它
- _BootLoader_ 也就是加载器，加载Application用的
- Application 也就是BoatFly本体<br />

## **BootLoader的启动逻辑如下图所示**
![BootLoader流程图](https://github.com/Wenkrangha/BoatFly/assets/104246750/0948ea82-043c-4236-be26-2477cde4da67)

## 对于开发者
我们该如何正确的编译完整的BoatFly呢？
- 编辑BoatFly的MainData中的版本信息
- 正常编译一次BoatFly
- 将编译好的Application放进BootLoader的资源文件夹
- 编辑BootLoader的MainData(与Application的保持一致)
- 编译BootLoader<br />

这样完整的BoatFly就编译出来了<br />
但是呢,如果直接编译Application并加载也是可以的，适用于开发者，这样测试起来比较迅速<br />
或者你可以直接替换 **plugins/BoatFly/version** 下的Application，再重载BL, 加载器也会帮你正确加载<br />
由于从1.5.4开始，插件拥有了自动更新，这对开发者来说很不友好，你可以在LoadEvent中禁用它
- 直接注释有 UpgradeCheck 的这一行