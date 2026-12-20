# javascript web服务器设计

## 控制器设计

在当前的这个基于javascript脚本的服务器设计中，一个javascript脚本文件就相当于一个文件夹。在一个javascript脚本中的符合特定签名的函数就是一个控制器。例如：

```javascript
// user.js

/**
 * 登录控制器
 * 
 * @param {string} account 
 * @param {string} password 
 * 
 * @post
 * @access *
*/
function login(account, password) {
    // 控制器路径为 /user/login
    response.success(1);
}

/**
 * 退出控制器
 * 
 * @post
 * @access user
*/
function logout() {
    // 控制器路径为 /user/logout
    response.error("invalid user token");
}
```

需要用作为控制器的javascript函数需要在注释文档中通过@get,@post,@put,@delete等注释来进行。没有这些标记的javascript函数将不会被解析为具体的web控制器

在javascript函数的注释文档中，@access标记用于指定该控制器的访问权限，可以是user,admin,*等。其中*表示任何人都可以匿名访问该控制器。其他的字符串表示只能够拥有对应的角色标签的用户才可以进行访问。这个访问权限控制会需要通过一个继承了AccessController的对象来控制，AccessController的类型定义大致为：

```javascript
class AccessController {
    
    constructor() {
        this.access = {};
    }

    /**
     * 检查访问权限
     * @param {string} access 从控制器函数的注释文档中解析出来的``@access``访问权限标签文本字符串
     * 
     * @return 返回true表示可以访问当前的控制器，返回false则会相应的返回一个403错误
    */
    public checkAccess(access: string): boolean {
        if (access === "*") {
            return true;
        } else {
            // 通过cookie拿到后台session缓存数据，从cookie对应的session缓存数据中获取用户id，
            // 然后根据用户id查询数据库或者直接从session中读取用户角色标签相关的缓存数据来获取当前用户的角色信息
            // 返回比对结果
        }
    }
}
```

假若javascript web服务器所监听的根文件夹位于/wwwroot中，则/wwwroot/user.js中的login控制器的访问路径为/user/login，logout控制器的访问路径为/user/logout。假若javascript脚本位于一个子文件夹中，则控制器路径相应的还要添加对应的子文件夹路径，例如/wwwroot/platform/user.js中的login控制器的访问路径为/platform/user/login，logout控制器的访问路径为/platform/user/logout。

## http响应对象

在这个服务器中，有一个名称为``response``的全局对象，用于封装http响应对象。这个对象的类型定义大致为：

```javascript
class response {

    // 请注意，下面的两个两个函数都用于api响应输出。输出的json采用
    // G:\GCModeller\src\runtime\httpd\src\Flute\HttpMessage\JsonResponse.vb
    // 对象封装做json序列化
    // http响应代码都是200
    // 差异在code错误码上

    // 返回一个错误码为0的json响应结果
    success(value: any);
    // 返回一个错误码为500的json响应结果
    error(value: any, code: number = 500);
}
```

对于success和error这两个函数而言，调用这两个函数都是会立即结束当前的脚本执行流程的，例如：

```javascript
function login(account, password) {
    response.success(1);

    // 下面的代码都将不会被执行
    // 因为在调用了response.success或者response.error之后，整个控制器函数是立即结束执行了的
    console.log("this code will not be executed");
    throw "this error will never be thrown";
}    
```

