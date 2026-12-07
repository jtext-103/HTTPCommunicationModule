# CFET2 HTTP Communication Module

## Cfet2NoEvent

HTTP JSON/MessagePack 资源响应始终携带资源目录确定的 `NoEvent` 字段，不依赖 `ResourceInfoMidware`。读取、写入行为保持正常。新 Core 的远程 `SubscribeResource` 允许一次 GET，然后在 `NoEvent=true` 时返回 `Skipped`，不注册事件，不启动轮询。


CFET2 的 HTTP 通信模块。它将 HTTP 请求映射为本地 `Hub` 资源访问，也让 CFET2 节点通过 `http://` URI 访问远程资源。

## 功能

- 注册 `http` 协议，支持 HTTP Server 与远程资源访问。
- 将 `GET`、`POST`、`PUT` 分别映射为 `get`、`set`、`invoke`。
- 返回完整 `ISample.Context`，支持 JSON 和 MessagePack。
- 支持 URI path/query、JSON 数组、JSON 对象和 CFET2 输入信封。
- 默认启用 CORS 并处理 `OPTIONS` 预检请求。
- 兼容旧 Nancy HTTP CM 的主要协议边界。

## 快速开始

HTTP 模块 `1.1.4` 依赖 `CFET2Core 3.3.1` 和 `MessagePack 3.1.12`。使用以下命令安装正式包。

```powershell
dotnet add package CFET2Core --version 3.3.1
dotnet add package Jtext103.CFET2.HTTPCommunicationModule --version 1.1.4
```

注册并启动模块：

```csharp
using Jtext103.CFET2.HTTPCommunicationModule;

var http = new HTTPCommunicationModule(new Uri("http://0.0.0.0:8001/"));
host.MyHub.TryAddCommunicationModule(http);
host.MyHub.StartCommunication();
```

## 配置与扩展

- 当前只注册 `http`；不提供 HTTPS、TLS、认证或授权能力。
- 可通过 `CFET2_WEB_UI_ROOT`，或程序/当前目录下的 `views` 提供 Web UI 静态资源。
- 非法 JSON body 当前可能导致 500 响应；这是已知边界，暂不修复。
- 源码测试需要 .NET 10 SDK：`dotnet test .\TestCode\TestCode.csproj`。

## 文档

- [实现说明与测试边界](Doc/HTTPCM实现说明与测试边界.md)

## 构建与发布

默认分支的 GitLab `versionBuild` 任务负责版本处理、Release 测试、构建和打包。GitLab 的 `publish` 任务把包交给共享 GitHub 发布仓库并等待结果。GitHub Actions 通过 NuGet Trusted Publishing 上传至 NuGet.org，并将结果回传 GitLab。 [GitLab 流水线配置](.gitlab-ci.yml) · [发布脚本](ci/publish-via-github.sh)

默认递增补丁版本。提交说明末尾的 `-a` 或 `-b` 分别递增主版本或次版本，并将低位版本归零。`-sameversion` 使用当前版本并省略版本回写。`-notest` 跳过测试，构建、打包和发布继续执行。仅更新文档时可用 `[skip ci]` 跳过流水线。

更新 Core 依赖前先确认目标 Core 包能从 NuGet.org 还原。HTTP 模块发布并可还原后，CFET2App 再更新包引用和运行产物。

## 许可证

本项目采用 [MIT 许可证](LICENSE)。

## 如何引用

如果您在研究中使用了 [CFET2 HTTP 通信模块](https://github.com/jtext-103/HTTPCommunicationModule)，请在论文中注明组件名称、版本和仓库地址，并引用以下介绍 CFET 框架的论文。

Wei Zheng, Yuxing Wang, Ming Zhang, Zhou Yang, Yuan Pan. Designing CODAC system for tokamaks using web technology. *Fusion Engineering and Design*, 146 (2019), 2379–2383. [DOI: 10.1016/j.fusengdes.2019.03.195](https://doi.org/10.1016/j.fusengdes.2019.03.195)
