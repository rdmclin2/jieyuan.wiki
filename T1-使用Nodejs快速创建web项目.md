# 使用Nodejs快速创建web项目
[Express](http://expressjs.com)是基于[Nodejs](https://nodejs.org)的一个快速web开发框架,它提供了一个`Express application generator`可以帮助我们快速创建应用的骨架。
使用如下命令安装generator:
```
$ npm install express-generator -g
```
安装完成后用以下命令生成骨架:
```
$ express -e myapp
```
`-e`选项代表使用EJS模板引擎。
生成后的应用文件结构如下:
```
.
├── LICENSE
├── README.md
├── app.js
├── bin
│   └── www
├── package.json
├── public
│   ├── images
│   ├── javascripts
│   └── stylesheets
│       └── style.css
├── routes
│   ├── index.js
│   └── users.js
└── views
    ├── error.ejs
    └── index.ejs

7 directories, 10 files
```

- `app.js`是express的设置文件
- `bin/www`是express执行文件
- `package.json`是nodejs项目的配置文件，用于保存应用信息与依赖管理
- `public`文件夹为web应用的资源文件夹
- `routes`保存路由文件
- `views`保存网站的ejs视图代码

然后执行`$ npm install`安装项目依赖,该命令根据`package.json`文件中描述的`dependencies`安装依赖，默认安装到`node_modules`文件夹下。例如自动生成的`package.json`文件如下:
```
{
  "name": "NodeTurtorials",
  "version": "0.0.0",
  "private": true,
  "scripts": {
    "start": "node ./bin/www"
  },
  "dependencies": {
    "body-parser": "~1.13.2",
    "cookie-parser": "~1.3.5",
    "debug": "~2.2.0",
    "ejs": "~2.3.3",
    "express": "~4.13.1",
    "morgan": "~1.6.1",
    "serve-favicon": "~2.3.0"
  }
}
```
通过`$ npm start` 或者直接`$ node ./bin/www`启动项目,打开浏览器输入`localhost:3000`查看效果。