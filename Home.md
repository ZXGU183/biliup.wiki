# 欢迎使用我的biliup分叉！

这里提供[**助理性模板**](https://github.com/ZXGU183/biliup/wiki/%E6%A8%A1%E6%9D%BF)以帮助你快速上手此软件

截至公元2025年7月20日，可以访问的官方文档站链接是 [https://docs.biliup.rs](https://docs.biliup.rs) ，此外我在本仓库网址填写了[文档站的仓库链接](https://github.com/viondw/viondw.github.io/tree/main/docs/guide)

想要讨论本仓库的发展方向，以及任何意见交流，欢迎来到我的矩阵群里提出→[![Chat on Matrix](https://img.shields.io/badge/Matrix-%23biliup--fork%3Amozilla.org-06D7A0?logo=matrix)](https://matrix.to/#/#biliup-fork:mozilla.org)←如果暂时难以实现你需求的修改，本分叉的开发者会帮你整理issue的内容并和你商议合理地创建issue，在官方上游的issue同样会被查收。

我会尽力**及时跟进平台改动**进行修复和更新，根据手头上的环境尽快发版。**最新更新**一般会先同步到本仓库的[develop分支](https://github.com/ZXGU183/biliup/tree/develop)，**必要时会发布[预发行版（Pre-Releases）](https://github.com/ZXGU183/biliup/releases)**

在以维持目前主要使用习惯优先的条件下，这个分叉将会合并有益更改和有用的功能，并通过回滚等操作修正不符合主流行为及状态的变更。

_如果你觉得上游主仓库处理拉取请求不及时，那么也可以提交到此分支。如果被合并，我会携带你的提交信息向上提交（你也可以向我提出要求）_

## 改动方向

* 把`/crates`目录用**子模块**的方式挂载到仓库，跟踪上游[biliup](https://github.com/biliup/biliup)和[biliup-rs](https://github.com/biliup/biliup-rs)仓库进行更新（包括合适的拉取请求）

* 持续为Windows提供单文件版本，且不会放弃wheel打包方式的发行包以维护在任何3.9及以上版本的python环境兼容性，_除非有其他更好更巧夺天工的项目能够实现此项目的功能_

* 维护各种构建流程，如果你有需要兼容的架构和镜像与系统，请在测试无误后创建拉取请求给我！

<img width="256" height="256" alt="rs" src="https://github.com/user-attachments/assets/c2d28acb-7c2c-45d6-a5ba-305f44311bca" />

