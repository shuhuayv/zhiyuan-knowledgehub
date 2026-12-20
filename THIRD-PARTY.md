# 第三方组件与对应源码

知源课程项目代码按 GNU AGPL v3 发布，完整许可证位于 [LICENSE](LICENSE)。软件包中的第三方组件继续适用其原许可证。

| 组件 | 用途与许可 | 对应版本的来源 |
| --- | --- | --- |
| PyMuPDF 2.1 | Windows 便携版的 PDF 文本解析。Artifex，GNU AGPL v3。 | [PyMuPDF 2.1 源码发布页](https://pypi.org/project/PyMuPDF/2.1/#files)，下载 `pymupdf-2.1.tar.gz)。 |
| MuPDF 1.28.6 | PyMuPDF 使用的 PDF 引擎。Artifex，GNU AGPL v3。 | [MuPDF 1.28.6 对应源码](https://github.com/ArtifexSoftware/mupdf/tree/1.28.6)及[构建文档](https://mupdf.readthedocs.io/en/1.28.6/guide/install.html)。 |
| CPython 3.13.14 | Windows 便携版附带的 Python。原许可证文本位于包内 `python/LICENSE.txt`。 | [CPython 3.13.14 源码](https://github.com/python/cpython/tree/v3.13.14)。 |
| Microsoft Edge WebView2 SDK 1.0.3856.49 | Windows 桌面容器所需的 Microsoft 组件，适用 Microsoft SDK 许可。 | [对应 NuGet 版本与许可](https://www.nuget.org/packages/Microsoft.Web.WebView2/1.0.3856.49)。 |
| Vue 3 | 网页界面，MIT。版本见源码的 `web/package-lock.json`，许可文本位于 `licenses/Vue-MIT.txt`。 | [Vue 3 源码及版本](https://github.com/vuejs/core/releases)。 |

知源对应源码、桌面启动器构建脚本、网页资源和依赖清单位于同一 [GitHub Release](https://github.com/shuhuayv/zhiyuan-knowledgehub/releases/tag/release-2026-12-20) 的 `zhiyuan-source.zip`。
