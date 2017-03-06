一.相关错误定义
1. U_OK： 0000
2. 

二. api定义
(1) 运营系统 login
1.url: /channel_op/v1/api/login
2.send: {moble:"15888881234", password: "111111"}
3.recv: {"respcd: "0000"}

(2)发送验证码 sms_send 
1.url: /channel_op/v1/api/sms_send
2.send: {mobile: "13422222222"}
3.recv: {respcd: U_OK, v_code: "1234"}
备注：验证码用4位整型数字, 验证码60S有效期， 需要在按钮上计数。

(3)更新登录密码 passwd_change


