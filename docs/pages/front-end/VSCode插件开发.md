# VSCode 插件开发

## 1. 环境搭建

1. 安装好 npm 之类的环境
2. 安装脚手架

    ```bash
    npm install -g yo generator-code
    ```

3. 初始化项目

    ```bash
    yo code
    ```

    然后按照提示配置，会生成相应的项目目录，示例如下

    ![图 1](../images/2021-12-03_75.png)  

4. 运行测试，按`F5`进入测试，在命令面板 (Ctrl+Shift+P) 中输入 Hello World 命令

   > 右下角会显示 `Hello World from Aniku!` 的提示

## 2. packs 开发

1. 跟一般开发vscode插件一样，运行 `yo code`, 选择 `New Extension Pack`

- [Extension Packs🔗](https://code.visualstudio.com/blogs/2017/03/07/extension-pack-roundup)

## 3. 打包

1. 安装打包工具，有 node 和 npm 版本要求，需要注意

    ```bash
    npm install -g @vscode/vsce
    ```

2. 在 vscode 插件目录下运行下面的命令，生成的 vsix 文件就是打包好的插件
    > 生成好的 vsix 文件不能直接拖入安装，只能从扩展的右上角选择 Install from VSIX 安装

    ```bash
    vsce package
    ```

- [写一个VSCode扩展🔗](https://kuizuo.cn/vscode-extension/#%E6%9C%AC%E5%9C%B0%E6%89%93%E5%8C%85)

## 4. 参考

- [vscode 插件开发指南（一）-理论篇🔗](https://juejin.cn/post/6960626872791072798#heading-0)
- [vocode 插件开发中文文档🔗](https://liiked.github.io/VS-Code-Extension-Doc-ZH/#/get-started/your-first-extension)
- [vscode 插件开发及常用 API 介绍🔗](https://juejin.cn/post/6844903811941679117)
