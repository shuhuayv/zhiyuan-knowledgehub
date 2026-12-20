# 知源 KnowledgeHub

知源把企业文档变成可检索的知识库。查制度、找条款、核对问答出处，都可以在同一个工作区完成。提供 Windows 桌面版和本机启动的网页版。默认本地检索和原文摘录，无需 API Key。

**[下载 Windows 便携版](https://github.com/shuhuayv/zhiyuan-knowledgehub/releases/download/release-2026-12-20/zhiyuan-windows-portable.zip)**　|　**[下载网页版](https://github.com/shuhuayv/zhiyuan-knowledgehub/releases/download/release-2026-12-20/zhiyuan-web.zip)**　|　**[下载精简源码](https://github.com/shuhuayv/zhiyuan-knowledgehub/releases/download/release-2026-12-20/zhiyuan-source.zip)**　|　[版本说明和校验值](https://github.com/shuhuayv/zhiyuan-knowledgehub/releases/tag/release-2026-12-20)

## 界面展示

### Windows 桌面工作台

[![知源 Windows 桌面工作台，左侧是导航，中间是工作台与知识星图入口](screenshots/01-desktop.jpg)](screenshots/01-desktop.jpg)

工作台集中显示已入库文档、可检索片段和历史问答。从这里可以导入资料，也可以直接提问。

| 网页工作台 | 知识库 |
| --- | --- |
| [![知源网页版工作台](screenshots/02-web-overview.jpg)](screenshots/02-web-overview.jpg) | [![知源网页版知识库与文档列表](screenshots/03-documents.jpg)](screenshots/03-documents.jpg) |
| 在浏览器查看工作区状态，从导航进入问答、检索或评估。 | 按名称筛选资料，查看索引片段和文档原文。 |

| 关键词检索 | 有依据的问答 |
| --- | --- |
| [![住宿标准关键词命中的制度片段](screenshots/04-search.jpg)](screenshots/04-search.jpg) | [![住宿报销问答及引用卡片](screenshots/05-answer.jpg)](screenshots/05-answer.jpg) |
| 搜索「住宿标准」，直接查看匹配到的制度片段。 | 问「国内出差住宿标准是多少」，回答同时展示来源，方便核对。 |

| 定位引用原文 | 证据不足提示 |
| --- | --- |
| [![引用打开后显示的差旅制度原文](screenshots/06-citation.jpg)](screenshots/06-citation.jpg) | [![无关问题的证据不足提示](screenshots/07-no-evidence.jpg)](screenshots/07-no-evidence.jpg) |
| 点击回答里的引用编号，跳到对应的制度片段核对金额和适用范围。 | 资料覆盖不到的问题会提示证据不足，引用区同步显示状态。 |

| 固定题集评估 | 知识星图 |
| --- | --- |
| [![检索评估的通过题数、首位命中和逐题结果](screenshots/08-evaluation.jpg)](screenshots/08-evaluation.jpg) | [![以星图展示的演示资料与主题](screenshots/09-knowledge-map.jpg)](screenshots/09-knowledge-map.jpg) |
| 逐题检查来源排序和无关题拒答，并可导出 JSON。图中 16/16 来自内置虚构样例的本地检索。 | 通过星图浏览演示文档和关联主题。 |

### 手机尺寸布局

<a href="screenshots/10-mobile.jpg"><img src="screenshots/10-mobile.jpg" alt="390 像素宽的手机浏览器问答布局" width="280"></a>

窄屏下输入框、回答和引用按阅读顺序纵向排列。截图在 390 像素宽浏览器中测试。

## 下载后怎么用

| 想做什么 | 选择 | 操作 |
| --- | --- | --- |
| 直接用 Windows 软件 | [Windows 便携版](https://github.com/shuhuayv/zhiyuan-knowledgehub/releases/download/release-2026-12-20/zhiyuan-windows-portable.zip) | 完整解压，双击 `知源.exe`。需要 64 位 Windows 和 Microsoft Edge WebView2。 |
| 用浏览器体验 | [网页版](https://github.com/shuhuayv/zhiyuan-knowledgehub/releases/download/release-2026-12-20/zhiyuan-web.zip) | 解压后用 Python 3.10+ 运行，Windows 可以双击 `打开网页版.cmd`。浏览器访问 `http://127.0.0.1:8080/`。 |
| 阅读或修改项目 | [精简源码](https://github.com/shuhuayv/zhiyuan-knowledgehub/releases/download/release-2026-12-20/zhiyuan-source.zip) | 解压后阅读包内 README，里面有桌面与网页源码、依赖清单和构建脚本。 |

## 实现与许可

网页版采用 Vue 3 和 Vite，桌面窗口使用 WebView2。两端复用 Python、SQLite 和 BM25 检索核心。设置中可以分别启用语义检索与 GLM 生成。

项目基于课程小组工程演进。知源项目代码按 [AGPL-3.0-only](LICENSE) 发布。第三方组件继续适用其各自的许可证，详见 [第三方组件和对应源码](THIRD-PARTY.md)。
