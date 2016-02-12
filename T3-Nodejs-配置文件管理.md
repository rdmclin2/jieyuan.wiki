原文地址[Nodejs 配置文件管理](http://mclspace.com/2016/02/12/nodejs-tutorials-3/)

本文使用的配置管理方案来自于[MEAN Web开发](http://www.amazon.cn/MEAN-Web开发-哈维夫/dp/B012R5A30C/ref=sr_1_1?ie=UTF8&qid=1455266935&sr=8-1&keywords=MEAN)一书

我们开发的程序往往会运行在不同的环境中，例如开发，测试，生产等,比如开发时连接到的数据库里面的数据是模拟出来的，而生产环境要连接到实际的数据库上，测试的时候可能需要另一个数据库,因此我们需要让程序能根据不同的运行环境来载入不同的配置文件。另外，我们使用的第三方模块也很可能需要配置文件，将这些配置文件集中起来进行管理，这样在环境变化或模块配置变化的时候我们就不需要改动源代码，配置与使用分离。

本文使用js文件作为配置文件格式，其他常见的格式还有json,yaml等,另外也可以使用[config](https://www.npmjs.com/package/config)模块进行配置管理,详细的请查阅[Node.js 项目的配置文件](https://cnodejs.org/topic/55fac7eced1da72438e33a7d)

使用本文的配置管理方案后[结缘](https://github.com/rdmclin2/jieyuan)的config文件结构类似如下所示:
```
$ tree config
config
├── config.js
├── env
│   ├── development.js
│   ├── production.js
│   └── test.js
├── mongoose.js
├── passport.js
└── strategies
    ├── bearer.js
    └── local.js
```

# 环境配置
首先在config文件夹下创建`env`文件夹以及`development.js`，`test.js`和`production.js`，分别用于开发，测试，生产环境下.
```
mkdir env && cd $_ && touch development.js test.js production.js
```
写入部分配置项，如`development.js`:
```
module.exports  = {
    sessionSecret : 'developmentSessionSecret',
    db: 'mongodb://localhost/test'
}
```
在test.js和production.js中可以写入不同的db.然后创建`config.js`文件,写入以下代码:
```
module.exports = require('./env/' + process.env.NODE_ENV + '.js');
```
这句代码会根据当前的`NODE_ENV`加载合适的配置文件,node默认情况下为`development`模式,我们可以设置NODE_ENV环境变量或在运行node前指定环境变量。
```
$ NODE_ENV=test PORT=9807 node ...
```
在需要用到环境设置的时候引入`config.js`文件即可,如:
```
var config = require('./config')
```

# 模块配置
可以将第三方模块的配置也放到`config`中来统一管理，以`mongoose`为例,在config文件夹下创建`mongoose.js`文件,写入如下代码:

```
var config = require('./config'),
    mongoose = require('mongoose');


module.exports = function(){
    var db = mongoose.connect(config.db,function(err) {
        if(err) {
            console.log('connection error', err);
        } else {
            console.log('connection successful : ' + config.db);
        }
    });
    return db;
};
```

引入配置信息，读取db，然后使用mongoose连接,导出该函数,然后在需要链接数据库的时候使用:
```
var Mongoose = require('../config/mongoose');
var db =  Mongoose();
```
进行数据库连接.

