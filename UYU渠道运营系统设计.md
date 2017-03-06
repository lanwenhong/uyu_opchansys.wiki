# 一.相关错误定义
1. U_OK： 0000
2. 
## 
二. api定义
(1) 运营系统 login
方法: post
1.url: /channel_op/v1/api/login
2.send: {moble:"15888881234", password: "111111"}
3.recv: {"respcd: "0000"}
备注：只允许SUPER角色登录

(2)发送验证码 sms_send 
方法：post
1.url: /channel_op/v1/api/sms_send
2.send: {mobile: "13422222222"}
3.recv: {respcd: U_OK, v_code: "1234"}
备注：验证码用4位整型数字, 验证码60S有效期， 需要在按钮上计数。

(3)更新登录密码 passwd_change
方法：post
1.url: /channel_op/v1/api/passwd_change
2.send:{mobile: "16800090008", v_code:"1234", new_pass:"xxxxxxx"}
3.recv:{"respcd:U_OK}

(4)获取渠道数量和门店数量 chan_store_total
方法:post
1.url: /channel_op/v1/api/chan_store_total
2.send:{userid: 123456}
3.recv:{respcd:U_OK, chan_total:123, store_total:123}

(5)渠道信息获取和修改 chaninfo
方法：get
1.url:/channel_op/v1/api/chaninfo
2.send:{chan_id: 123456}
3.recv:{respcd:U_OK, channel_name: "渠道, legal_person: "张三", idnumber: "511xxxxxxxxx", ...}

方法：post
1.url: /channel_op/v1/api/chaninfo
2.send:{chan_id:123456, channel_name: "渠道, legal_person: "张三", idnumber: "511xxxxxxxxx", ...}
3.recv:{respcd:U_OK}
备注：具体渠道相关信息请参照DB设计字段。

(6)新建渠道
方法：post
1. url: /channel_op/v1/api/newchan
2. send:{mobile: "13568786666", channel_name: "渠道, legal_person: "张三", idnumber: "511xxxxxxxxx", ...}
3. recv:{respcd:U_OK, chan_id: 123456}

(7)新建门店
方法：post
1.url: /channel_op/v1/api/newstore
2.send:{mobile:"13689897878", chan_id:123456, store_type:0, ....}
3.recv:{respcd:U_OK, store_id:123456}

(8)添加/查看 视光师傅
方法：post
1.url:/channel_op/v1/api/eyesight
2.send:{store_id:123456, eyesight_id:123456}
3.recv:{respcd:U_OK}
方法：get
1. url:/channel_op/v1/api/eyesight
2.send:{mobile:15882898980}
3.recv:{respcd:U_OK, nike_name:"张三", name:"张三"}

(9)设备管理
方法：post
1. url: /channel_op/v1/api/dev
2. send: {chan_id:123456, store_id:123456, dev_id:1234, dev_name:"训练仪器"}
3. recv:{respcd:U_OK}















