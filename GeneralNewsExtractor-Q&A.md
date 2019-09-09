## Question & Answer

### GeneralNewsExtractor(以下简称GNE)是爬虫吗？

GNE不是爬虫，它的项目名称`General News Extractor`表示`通用新闻抽取器`。它的输入是HTML，输出是一个包含新闻标题，新闻正文，作者，发布时间的字典。你需要自行设法获取目标网页的HTML。

### GNE支持翻页吗？

GNE不支持翻页。因为GNE不会提供网页请求的功能，所以你需要自行获取每一页的HTML，并分别传递给GNE。

### GNE支持哪些版本的Python？

不小于Python 3.6.0

