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

## 如何使用 Github Actions 来编译BoatFly
这并不是什么难事情，跟着步骤就行了 <br />
- 分支这个项目与BoatFly-Bootloader，点击Fork进行分支 **（就在Star的左边）**
- 修改BF与BL的MainData,将其中的版本号与版本数字更改为更高的数字（否则BoatFly加载器不会为你替换更新你自己编译插件）
- 点击Actions项目栏
- 进入BuildFully模块
- 修改流程文件,将其中的仓库地址改成自己的（帮你标注好了）
- 接下来，用你的Git提交新的代码，构建器就会自动运行，你就可以在buildFully中看见
- 等编译好之后，就可以下载工件了 <br />

**可能有人说，你这不更复杂吗，但是如果每一次都用第一个方法的话，可能会更加麻烦（** <br />
所以我建议开发者们还是用这个方法比较好
