# 用户

``` ts
class user {
  email: string;
  username: string;
  nickname: string;
  // 密码 sha-254加密 base64编码
  passwd: string;
  // 其他数据
  meta: [{key:string,value:any}];
}
```
