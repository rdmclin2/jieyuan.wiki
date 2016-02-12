[原文地址](http://mclspace.com/2016/02/13/nodejs-tutorials-4/)

在[结缘的功能设想-初步](http://mclspace.com/2016/02/12/jieyuan-functions-initial/)中我们为[结缘](https://github.com/rdmclin2/jieyuan)的用户字段进行了定义，在本篇中我们使用Mongoose为用户模型进行数据库建模。Mongoose是基于nodejs的mongodb ORM,类似java的Hibernate。

PS: 本文假设您已经安装了mongodb环境.

**可以查看[结缘](https://github.com/rdmclin2/jieyuan)的代码加深理解**.

# 连接数据库
首先安装`mongoose`模块
```
$ npm install mongoose
```
在`config`文件夹下新建mongoose.js文件,写入:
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

在`bin/www`文件首部添加如下代码:
```
process.env.NODE_ENV = process.env.NODE_ENV || 'development'; //设置默认环境为development

var Mongoose = require('../config/mongoose');
var db =  Mongoose();
```

安装`nodemon`模块,该工具可以帮助我们在改变代码时自动重启应用，免去手动重启的麻烦.
```
$ npm install -g nodemon
```

然后我们验证代码有无错误,首先开启数据库`sudo mongod`,然后使用`nodemon`启动
```
$ nodemon
```
输出`connection successful`字样即为配置正确。

# 创建用户模型
在`models`文件夹下创建`model_user.js`文件,根据我们在[结缘的功能设想-初步](http://mclspace.com/2016/02/12/jieyuan-functions-initial/)中对用户的建模,写入如下代码:
```
var mongoose = require('mongoose');
var Schema = mongoose.Schema;

var UserSchema = new Schema({
    name: String,
    username: {
        type: String,
        unique: true,
        trim: true,
        required: true,
        index: true
    },
    email: {
        type: String,
        validate: {
            validator: function(email) {
                return /^[a-zA-Z0-9.!#$%&’*+/=?^_`{|}~-]+@[a-zA-Z0-9-]+(?:\.[a-zA-Z0-9-]+)*$/.test(email);
            },
            message: '{VALUE} is not a valid email!'
        }
    },
    password: {
        type: String,
        required: true
    },
    state: {
        type: String,
        enum: ["single", "inlove"]
    },
    gender: {
        type: String,
        enum: ["male", "female", "unknown"],
        default: "unknown"
    },
    phone_no: String,
    accessToken: String,
    avatar: String,
    location: String,
    url: String,
    signature: String,
    created_at: {
        type: Date,
        default: Date.now
    },
    updated_at: Date
});

UserSchema.set('autoIndex', false);

// on every save, add the date
userSchema.pre('save', function(next) {
  var currentDate = new Date();
  this.updated_at = currentDate;
  next();
});

module.exports = mongoose.model('User', UserSchema);
```
`Schema`定义了用户的数据结构，`model`将其建模，这里我们取模型为`User`,mongoose将为我们自动创建`users`的`collection`。这里后面会添加很多自定义方法，目前暂时是最基础的形式。

Mongoose也为我们提供了很多方便的验证器，如`required`,`unique`,`enum`等,同时也提供了自定义验证器`validate`，详细请查阅文档[validator](http://mongoosejs.com/docs/api.html#schematype_SchemaType-validate)

使用`index`索引可以加快查询速度，但建立索引需要代价，应该给那些经常需要索引的列增加索引，另外应用启动的时候Mongoose会自动为每一个`schema`发送一个`ensureIndex`命令,开发环境用这个很好, 但是建议在生产环境不要使用这个,使用下面的方法禁用`ensureIndex`:
```
animalSchema.set('autoIndex', false);
//or
new Schema({}, {autoIndex: false});
```
