# AUTH API LIST
# > api 2.0

## GET /api/auth
查询登录状态,会通过cookies 里面的 token 来验证是否登录成功
## POST /api/auth
```data = {'username':'x' , 'password': 'y'}```

登录
## DELETE /api/auth
登出 ， 注销token 

# > api 3.0

## PUT /api/auth
```data={ 'email' : 'lijianggs@126.com' , 'password' : 'sbiasbia' , 'username' :  'testuser1' }```

注册 ， 成功后会向email 中发激活链接

## GET /api/auth/active/<hash_token>

激活 ， 成功后用户将成为激活状态

## POST /api/auth/reset/email 
```data={ 'email' : 'lijianggs@126.com' } ```

*尚未实现*(测试异步后再实现)

 验证登录，重设邮箱（需验证邮箱 后生效？ ）
## POST /api/auth/reset/password 
```data={ 'email' : 'lijianggs@126.com'  , 'password' : 'xxxxx'} ```

*尚未实现*(测试异步后再实现)

重设密码（需验证 后生效？ ）：
* 若已登录，根据 password 数据重设密码即可
* 若未登录，生产随机密码的激活链接发到对应 email 



# test
cd eHPC/tests
python main_test_local.py auth
