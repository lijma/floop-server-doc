# 三分钟首次评审挑战：体验可执行的用户反馈

这是一份用于练习反馈闭环的虚构 HTML 应用。无需准备自己的项目源码或集成 SDK。示例不包含真实交易、客户信息、网络请求或追踪。

[English guide](README.md)

## 开始练习

也可以[打开虚构示例的在线 v1 版本](https://lijma.github.io/lijma/examples/floop-first-review/v1/)，将这个 HTTPS 地址添加到 Floop 的网站评审版本中。下方 ZIP 方式仍可使用。

1. 下载 [booking-review-v1.zip](https://raw.githubusercontent.com/lijma/floop-server-doc/main/examples/first-review/booking-review-v1.zip)，其中只有一个独立的 `index.html`。也可以[下载 HTML 源文件](https://raw.githubusercontent.com/lijma/floop-server-doc/main/examples/first-review/index.html)在本地打开。
2. 打开 [Floop](https://floop-server.vercel.app/)，创建测试项目，将静态 ZIP 上传为一个版本。
3. 在项目预览中点击 **Share**，如有愿意参与的评审者，可以把分享链接发给对方。自己练习不等同于真实用户验证。
4. 假设你正在决定是否预约这个工作坊。指出页面中一处使你困惑的内容，并写下你期待看到的结果；尽量标注对应位置。可以点击 Continue，页面不会收取款项。
5. 通过 [Floop CLI](https://github.com/lijma/floop-client#review-and-resolve) 读取受影响版本的报告。让 Coding Agent 根据反馈和源码分析原因，提出小范围修改。发布修正版，验证实际效果之后，再关闭原版本的报告。

这个练习故意留下了一处尚不清晰的交互细节。不要提前告诉参与者答案；重点不是让对方同意设计者，而是观察反馈能否产生明确的、值得验证的修改。

## 四个信息让反馈更可执行

- **版本**：问题对应哪个发布版本？
- **位置**：发生在哪个页面、区域或者元素？
- **预期**：使用者希望发生什么？
- **实际**：使用者看到了什么结果？

## 欢迎真实反馈

如果你实际做过一次练习，欢迎通过 [产品试用反馈表](https://github.com/lijma/floop-server-doc/issues/new?template=product-feedback.yml)告诉我们哪个环节最难：上传、标注反馈、读取报告，还是验证新版本。请勿提交个人资料、账号凭证或真实客户数据。

[开始体验 Floop](https://floop-server.vercel.app/)。这是虚构练习，并非客户案例或实际市场验证结果。
