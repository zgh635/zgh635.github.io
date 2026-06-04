一、安装
Important

安装及其简单，但是也要认真看下面的步骤，一步一步来。

【创建仓库】点击[通过模板创建仓库](https://github.com/new?template_name=Gmeek-template&template_owner=Meekdai)，建议仓库名称为XXX.github.io，其中XXX为你的github用户名。

【启用Pages】在仓库的设置Settings中Pages->Build and deployment->Source下面选择Github Actions。

【开始写作】打开一篇issue，开始写作，并且必须添加一个标签Label（至少添加一个），再保存issue后会自动创建博客内容，片刻后可通过https://xxx.github.io/ 访问（可进入Actions页面查看构建进度）。

【手动全局生成】这个步骤只有在修改config.json 文件或者出现奇怪问题的时候，需要执行。

通过Actions->build Gmeek->Run workflow->里面的按钮全局重新生成一次