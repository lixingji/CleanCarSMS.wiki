# IWash云洗接口文档
***

后台管理登录页：http://119.29.8.60

***

账号：admin  初始密码：123456

# 1. 基础定义
##  1.1 数据类型
JSON
## 1.2 字符编码
UTF-8
## 1.3 参数命名
参数以及返回的数据统一采用“小驼峰法”

# 2. 对象定义
## 2.1 实体类定义
### 2.1.1 sl_user（用户）
名称	类型	说明
id	int	用户ID

### 2.1.2 sl_user_detail（用户或公司详细信息）
### 2.1.3 sl_station（站点）
### 2.1.4 sl_device（设备）
### 2.1.5 sl_money（金额）
### 2.1.6 sl_recharge（充值）
### 2.1.7 sl_point（积分）
### 2.1.8 sl_order（订单）
### 2.1.9 sl_sys_msg（系统消息）
### 2.1.10 sl_activity（年年焕新等精品活动表）
### 2.1.11 sl_update（app版本升级表）
# 3. 安全定义
## 3.1 名词说明
Token：由服务端生成的令牌，其中包含的信息有IMEI，用户ID，sessionID,有效期
用户无操作30分钟后会自动删除token

IMEI：用户手机设备号
## 3.2 实现说明
在请求私密数据的时候，要进行加密传输。
请求参数中，token和imei是必选参数，参数imei是在客户端进过二次运算得出的加密后imei，在服务器端，拿到token和imei两个必选参数后，先查询token中的有效期进行判断，然后将参数imei进行解密，与token的imei进行比较判断，如都审核通过，方可进行接口的访问。
请求的总参数和返回值中，都要进行端对端的加密解密运算。
## 3.3 加密方式
md5
端对端加密解密运算方式，待定。
# 4. 接口定义
所有接口的前缀都是：http://119.29.8.60/index.php/
***
所有接口参数的上传方式都是用post
***
接口返回的时候都会有result:{state,description}这种格式的数据返回。state为状态，一般情况下state=1表示成功，description表示对请求结果的描述
## 4.1 用户
### 4.1.1 登录
接口url:Api/Login/login
***
上传方式:post
***
上传参数（必填）：phone(手机号),imei(手机串号，唯一识别号)
***

返回参数类型：json
***

返回数据格式：{result:{state,description},data:{}} 
***

返回数据说明：state等于1的时候表示成功，否则失败

***
![图解](http://119.29.8.60/data/iw_login.png)

### 4.1.2 获取验证码
接口url:Api/Login/getValidateCode
***

上传参数：phone(手机号 必填)
***

返回参数类型：json
***

返回数据格式：{result:{state,description},data:{code}} 
***

返回数据说明：state等于1的时候表示成功，否则失败


***
![图解](http://119.29.8.60/data/iw_code.png)
### 4.1.3 注册
接口url:Api/Login/register
***

上传参数：phone(手机号 必填),code(验证码 必填),imei（绑定的手机串号 必填），nickName（用户昵称，选填。不填就默认为云洗用户）
***

返回参数类型：json
***

返回数据格式：{result:{state,description},data:{}} 
***

返回数据说明：state等于1的时候表示成功，否则失败


***
![注册图解](http://119.29.8.60/data/iw_reg.png)
### 4.1.4 更新用户信息
接口url:Api/User/updateUserInfo
***

上传参数（除了说明是选填的，其他都必填）：token(令牌，必填)，imei(手机串号，必填), nickName(必填。昵称), avatar（头像文件，选填。用户头像）

返回参数类型：json
***

返回数据格式：{result:{state,description}} 
***

返回数据说明：state等于1的时候表示成功，否则失败
![图解](http://119.29.8.60/data/iw_updateUser.png)
## 4.2 用户金额
### 4.2.1 查询用户会员余额
接口url:Api/Money/queryRestMoney
***

上传参数（必填）：token(令牌，必填)，imei(手机串号，必填)
***

返回参数类型：json
***

返回数据格式：{result:{state,description},data:[]} 
***
部分返回参数说明：品牌数据都在data里，有三个字段返回，brandName 品牌名称，logoUrl 图标，id 品牌的id
***

返回数据说明：state等于1的时候表示成功，否则失败
***
![图解](http://119.29.8.60/data/iw_money.png)
## 4.3 洗车站点
### 4.3.1 查询附近的站点
接口url:Api/Station/queryNearStations
***

上传参数（必填）：token(令牌，必填)，imei(手机串号，必填), lng (经度，必填)，lat (纬度), pageIndex(选填。页码，从0开始，默认为0。)，pageSize(选填。每页显示条数，默认10条)
***

返回参数类型：json
***

返回数据格式：{data,result}
***
返回数据说明：state等于1的时候表示成功，否则失败
***
![列表](http://119.29.8.60/data/iw_nearStation.png)
### 4.3.2 根据站点名称或者地名搜索洗车站点
接口url:Api/Station/searchStations
***

上传参数（必填）：token(令牌，必填)，imei(手机串号，必填), lng (当前手机定位的经度，必填)，lat (当前手机定位的纬度), pageIndex(选填。页码，从0开始，默认为0。)，pageSize(选填。每页显示条数，默认10条)，keyword (搜索关键字，必填)
***

返回参数类型：json
***

返回数据格式：{data,result}
***
返回数据说明：distance为距离站点的距离
***
![详情](http://119.29.8.60/data/iw_keyword.png)
### 4.3.3 查询当前站点所有洗车位的设备是否空闲的状态
接口url:Api/Station/queryDeviceState
***

上传参数（必填）：token(令牌，必填)，imei(手机串号，必填), stationId (站点id,必填)
***

返回参数类型：json
***

返回数据格式：{data,result}
***
返回数据说明：无
***
![详情](http://119.29.8.60/data/iw_deviceState.png)
## 4.4 版本升级
### 4.4.1 查询Android版本是否有升级
接口url:Api/Login/appAndroidUpdate
***

上传参数（必填）：无
***

返回参数类型：json
***

返回数据格式：{版本信息} 
***
部分返回参数说明：versioncode内部版本号（如1），versionname（外部版本号，如V1.0）,downloadurl(软件下载地址),updatelog(更新日志)，coverversion（强制覆盖更新版本号，强制覆盖该版本之前的所有版本）
***

返回数据说明：无
***
![详情](http://119.29.8.60/data/version.png)
### 4.4.2 查询IOS版本是否有升级
接口url:Api/Login/appIOSUpdate
***

上传参数（必填）：无
***

返回参数类型：json
***

返回数据格式：{版本信息} 
***
部分返回参数说明：versioncode内部版本号（如1），versionname（外部版本号，如V1.0）,downloadurl(软件下载地址),updatelog(更新日志)，coverversion（强制覆盖更新版本号，强制覆盖该版本之前的所有版本）
***

返回数据说明：无
***
![详情](http://119.29.8.60/data/version.png)
## 4.5 订单
### 4.5.1 提交订单
接口url:Api/Order/postOrder
***
上传参数（必填）：token(令牌，必填)，imei(手机串号，必填), stationId (站点id,查询站点信息的时候拿到的id),deviceNo (洗车设备的编号)，water （订单套餐中选择开启水枪时值为1，不开启为0），cleaner（订单套餐中选择开启清洁剂时值为1，不开启为0），sweeper（同上，吸尘器的开启状态），spinDrier（同上，脱水机的开启状态），O3（同上，臭氧的开启状态）
***

返回参数类型：json
***

返回数据格式：{result{state，description}}   
***
返回数据说明： state=1表示开机成功，不为1则是非会员需要支付才能开机等的原因。
***
![详情](http://119.29.8.60/data/iw_postOrder.png)
### 4.5.2 查询用户订单列表
接口url:Api/Order/queryOrderList
***

上传参数（必填）：token(令牌，必填)，imei(手机串号，必填), pageIndex(页码，从0开始，即传0的时候表示第一页，默认为0。选填)，pageSize（每页返回的数据条数，默认10条，选填）,status (状态，选填。不上传表示全部，0为未支付，1为已支付使用中，2为已完成)
***

返回参数类型：json
***

返回数据格式：{result，data}
***
返回数据说明：无
***
![详情](http://119.29.8.60/data/collectlist.png)
### 4.5.3 根据订单号查询订单详情
接口url:Api/Order/queryOrderDetailByOrderNo
***

上传参数（必填）：token(登陆令牌), imei（手机串号，必填），orderNo(订单号,必填)
***

返回参数类型：json
***

返回数据格式：{result，data}
***
返回数据说明：无
***