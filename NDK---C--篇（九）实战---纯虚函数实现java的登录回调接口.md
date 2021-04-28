
经过前面八篇内容的学习，相信各位看官已经可以真枪实弹的上战场了，今天我们就打响实战的第一枪。

今天我们模拟实现一下类似于java的登录回调接口。



## 1、先定义一个接口----ILoginResponse（全部纯虚函数）

```c++
class ILoginResponse {
public:
    virtual void loginSuccess(int code, string message, Result result) = 0;

    virtual void loginFailure(int code, string message) = 0;
};
```



## 2、登陆成功返回的数据模型----Result

```c++
class Result {
public:
    string userName;
    string password;

    Result(string username, string pwd) : userName(username), password(pwd) {

    }

    //运算符重载
    friend ostream &operator<<(ostream &_START, Result &bean) {
        _START << "name=" << bean.userName << ",password=" << bean.password << endl;
        return _START;
    }

};
```



## 3、接口的实现类----ILoginResponseImpl

```c++
class ILoginResponseImpl : public ILoginResponse {
public:
    void loginSuccess(int code, string message, Result result) override {
        cout << "ILoginResponseImpl-----loginSuccess" << endl;
        cout << "code=" << code << ",message=" << message << "result:=" << result << endl;
    }

    void loginFailure(int code, string message) override {
        cout << "ILoginResponseImpl-----loginFailure" << endl;
        cout << "code=" << code << ",message=" << message  << endl;
    }
};
```



## 4、登录按钮的点击事件----loginAction

```c++
void loginAction(string name, string password, ILoginResponse &response) {
    if ("hello" == name && "123456" == password) {
        Result bean(name, password);
        response.loginSuccess(200, "登录成功", bean);
    } else {
        response.loginFailure(12, "登录失败，账号或密码错误");
    }
}
```



## 5、用户输入

```c++
int main() {
    string name;
    cout << "请输入用户名：";
    cin >> name;

    string password;
    cout << "请输入密码:";
    cin >> password;

    ILoginResponse *iLoginResponse = new ILoginResponseImpl();
    loginAction(name, password, *iLoginResponse);

    if (iLoginResponse) {
        delete iLoginResponse;
        iLoginResponse = NULL;
    }

    return 0;
}
```



#### 	演习汇报：

​		 请输入用户名：hello
​				请输入密码:123456
​				ILoginResponseImpl-----loginSuccess
​				code=200,message=登录成功result:=name=hello,password=123456



## 下节预告：实弹演习（2）

