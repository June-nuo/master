# Ollama

## 一、概述

Ollama 是一款支持在本地运行多种开源大型语言模型，具有本地运行、开源模型支持、简化流程、高度定制且跨平台兼容等特性的软件平台。在 Cloud Studio 中，已内置 Ollama 环境，方便用户快速开展相关操作并探索模型功能。

## 二、快速开始

### 1. 操作步骤

Cloud Studio已内置Ollama环境以及llama3模型，您可以直接输入命令直接运行

```
# 查看Ollama语言模型列表
ollama list
# 选择语言模型，启动ollama
ollama run llama3:latest
```

### 2. 运行结果查看

以下是ollama的运行结果截图：

![](img\img-1.png)

输入ollama查看更多命令

![](img\img-2.png)

## 三、  模板介绍

### 1.  文件结构

当前目录树默认为workspace目录，完整文件结构如下：

```
root/
├── workspace/ # Cloud Studio 内置示例文件，仅该文件夹变更支持持久化
│   └── Readme.md
├── qcloud_hai/ # HAI 其他进程，如ComfyUI、WebUI等
│   └── ...
├── root/ # 一般模型文件存放在该文件夹
│   └── chatbot-ollama 
│       └── CONTRIBUTING.md
│       └── LICENSE
│       └── README.md
│       └── docker-compose.yml
│       └── __tests__
│           └── ...
│       └── k8s
│           └── ...
│       └── next-i18next.config.js
│       └── node_modules
│           └── ...
│       └── package.json
│       └── postcss.config.js
│       └── public
│           └── ...
│       └── styles
│           └── ...
│       └── tsconfig.json
│       └── utils
│           └── ...
│       └── Dockerfile
│       └── Makefile
│       └── SECURITY.md
│       └── components
│           └── ...
│       └── hooks
│           └── ...
│       └── next-env.d.ts
│       └── next.config.js
│       └── package-lock.json
│       └── pages
│           └── ...
│       └── prettier.config.js
│       └── services
│           └── ...
│       └── tailwind.config.js
│       └── types
│           └── ...
│       └── vitest.config.ts
│   └── ...
├── ...
```

### 2.  Ollama官方文档与资源

（1）Ollama 官方使用文档：

[GitHub - ollama/ollama: Get up and running with Llama 3.3, Mistral, Gemma 2, and other large language models.](https://github.com/ollama/ollama)

（2）查看更多Ollama语言模型：

[Ollama](https://ollama.com/search)

（3）Cloud Studio操作指南：

[Cloud Studio（云端 IDE） 使用 GPU 开发-操作指南-文档中心-腾讯云](https://cloud.tencent.com/document/product/1039/111290)

## 三、  常见问题

### 1.  如何查看Web预览

#### 方法一：通过公网IP拼接端口号访问

可以通过指定 IP 及端口号创建服务后，通过公网 IP 拼接端口号查看 web 预览效果。

详情请查看：[Cloud Studio（云端 IDE） 使用 GPU 开发-操作指南-文档中心-腾讯云](https://cloud.tencent.com/document/product/1039/111290)

注意事项：

由于目前仅 HAI 进阶型及其他非免费版本可自定义开放端口，以下方法仅限 HAI 进阶型及其他非免费版本可用。

#### 方法二：通过code server提供的proxy访问

可以在当前页面浏览器地址后拼接proxy/{port}/查看 Web 预览效果

```
https://xxxxxx.ap-xxxxxx.cloudstudio.work/proxy/{port}/
```

注意事项：

此方式可能会出现样式丢失的问题，官方不建议使用。如果您仍要使用该方式，可以参考文档[Securely Access & Expose code-server | code-server Docs](https://coder.com/docs/code-server/guide#accessing-web-services)获取更多帮助。

### 2.  出现 CUDA out of memory 的错误提示怎么办？

模型文件加载需要占用显存资源。如：载入8B模型，需要约16G显存。基础型可用显存15G左右，如需载入8B及以上模型，建议购买 HAI 进阶型，或可使用 Ollama 模板，使用内存加载模型。

### 3.  为什么关机后没法开机了？

对于免费基础型，创建时会全地域寻找有算力的地域创建。创建完实例，所在区会固定，下次开机时所在区有资源才能开机。

目前免费高性能空间不支持迁移地域，如遇到所在区没资源时会出现无法开机的情况。如果需要保证稳定可开机，建议购买 HAI 基础型或进阶型。通过创建自定义应用，并在控制台具有算力的地域中，利用保存的自定义应用创建的方式，来完成地域迁移。

### 4.  其他问题

点击链接查看更多帮助文档： [Cloud Studio（云端 IDE） 常见问题-文档中心-腾讯云](https://cloud.tencent.com/document/product/1039/33505)

## 帮助和支持

##### 欢迎加入Cloud Studio用户反馈群

当您遇到问题需要处理时，您可以直接通过到扫码进入Cloud Studio用户群进行提问.

- 腾讯云工程师实时群内答疑

- 扫码入群可先享受产品上新功能

- 更多精彩活动群内优享

<img title="" src="img\qr-code.jpeg" alt="" width="259">
