URL美化
一般情况下，Yii应用生成和接受形如http://www.domain.com/index.php?r=post/view&id=1的URL。这个URL分成几个部分：
表示主机信息的http://www.domain.com
表示入口脚本的index.php
表示路由的r=post/view
表示普通查询参数的id=1

# 隐藏入口文件
Nginx位置
****location / {****
    ****try_files $uri $uri/ /index.php?$args;****
****}****

Apache配置文件（放在入门文件同级目录）
RewriteEngine on
# 如果是一个目录或者文件，就访问目录或文件
RewriteCond %{REQUEST_FILENAME} !-d
# 如果文件存在，就直接访问文件，不进行下面的RewriteRule
RewriteCond %{REQUEST_FILENAME} !-f
RewriteRule . index.php
另外服务器需要开启rewrite模块。

配置UrlManager组件
打开@app/config/main.php中的components下面添加以下代码，如果想在全局生效可以将配置直接写入common模块下。
'components'=>[
...
    'urlManager' => [
        'enablePrettyUrl' => true,
        'showScriptName' => false,
     
        'suffix' => '.html',  // 伪后缀
        'rules'=>[
        	   'article/<id:\d+>' => 'article/view', // 文章详情 
               'articles/<country_id:\d+>' => 'article/index', // 文章列表
        ],
    ],
...
],


URL为美化路径：http://tool.frontend.com/index.php?r=index%2Findex
URL美化后路径：http://tool.frontend.com/index/index.html