<img width="40%" alt="image" src="https://github.com/ahxiaoqi/myAlfredWorkflows/assets/46811694/a1e3f497-b533-453c-9351-862cd2bf975c">
<img width="40%" alt="image" src="https://github.com/ahxiaoqi/myAlfredWorkflows/assets/46811694/d5dc31c6-61a3-496b-a969-2ce76e5a40ce">

这里都是一些我比较常用的一些操作

- 翻译相关(请求了百度翻译的api,官网地址https://fanyi-api.baidu.com/api/trans/product/desktop?fr=pcHeader)
  - 热键`option+D`
  - 关键字`fy`
- ip定位
  - 浏览器json格式化插件跳转,因为我一直都在用chrome,当前是写死的跳转谷歌浏览器,插件github地址https://github.com/zxlie/FeHelper
- 菜鸟教程linux命令页面跳转,快捷键ml
  - 这里有两个操作,一个是直接先ml+空格 之后输入分类名称,这里在菜鸟linux命令大全哪里基础之上加了vim,yum和其他,第二种是ml回车之后直接搜索命令关键字,因为菜鸟linux命令大全大部分都是`https://www.runoob.com/linux/linux-comm-{命令}.html`访问的,但是想vim,yum这种比较大的是单独地址.所以搞了这个么个查询
- 短信验证码
  - 关键字`yzm`,iphone开启短信转发之后可以在mac的短信中同步短信,少数派这个文章<https://sspai.com/post/73072>提到了短信内容是保存在短信应用的一个sqlite数据库中的,这个库中的文本信息一段时间后会变为空,但是提取个验证码足够了.目前使用的匹配验证码正则是这个`(?<![[-【])\d{4,}(?![\]】])`



