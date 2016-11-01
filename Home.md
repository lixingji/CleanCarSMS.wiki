# IWash云洗接口文档
***

后台管理登录页：http://119.29.8.60/index.php/Admin/Index/index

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

返回数据格式：{result:{state,description},data:{token}} 
***

返回数据说明：state等于1的时候表示成功，否则失败

***
登陆图解：见图片4.1.1.jpg
### 4.1.2 注册
接口url:Message/Login/register
***

上传参数（必填）：username(用户名),password(密码),role（角色 0普通用户，1修理厂，2汽配档口）
***

返回参数类型：json
***

返回数据格式：{result:{state,description},data:{token}} 
***

返回数据说明：state等于1的时候表示成功，否则失败


***
![注册图解](http://119.29.8.60/data/register.png)
### 4.1.3 更新用户信息(此接口没有用上)
接口url:Message/Login/updateUserInfo
***

上传参数（除了说明是选填的，其他都必填）：token(令牌)，nickName(选填。昵称),trueName(选填。真实姓名),avatar（选填。用户头像），gender(选填。性别)，age(选填。年龄)，signature（选填。个性签名），phone(选填。手机号)
***

返回参数类型：json
***

返回数据格式：{result:{state,description}} 
***

返回数据说明：state等于1的时候表示成功，否则失败
### 4.1.4 修改用户密码
接口url:Message/Login/modifyPsw
***

上传参数（必填）：token(令牌)，oldPsw(旧密码),newPsw(新密码)
***

返回参数类型：json
***

返回数据格式：{result:{state,description}} 
***

返回数据说明：state等于1的时候表示成功，否则失败
***
![修改密码](http://119.29.8.60/data/modifyPsw.png)
### 4.1.5 查询用户详情（此接口没有用到）
接口url:Message/Login/queryUserInfo
***

上传参数（必填）：token(令牌)
***

返回参数类型：json
***

返回数据格式：{result:{state,description},data:{}} 
***
部分返回参数说明：avatar头像，signature个性签名,role角色（0普通用户，1修理厂，2汽配档口,3管理员）,lastLoginIp(最后一次登录ip)
***

返回数据说明：state等于1的时候表示成功，否则失败
## 4.2 商店、品牌
### 4.2.1 查询车辆品牌列表  普通游客可见
接口url:Message/Shop/queryBrandList
***

上传参数（必填）：无
***

返回参数类型：json
***

返回数据格式：{result:{state,description},data:[]} 
***
部分返回参数说明：品牌数据都在data里，有三个字段返回，brandName 品牌名称，logoUrl 图标，id 品牌的id
***

返回数据说明：state等于1的时候表示成功，否则失败
***
![品牌](http://119.29.8.60/data/brandlist.png)
### 4.2.2 查询商店列表  普通游客可见
接口url:Message/Shop/queryShopList
***

上传参数（必填）：brandId(品牌id),type(类型。0表示全部，1表示新车件，2拆车件，3修理厂)， pageSize(每页显示条数，默认10),pageIndex(页码，从第0页开始)
***

返回参数类型：json
***

返回数据格式：{result:{state,description},data:[]} 
***
部分返回参数说明：品牌数据都在data里
***

返回数据说明：state等于1的时候表示成功，否则失败
***
![品牌](http://119.29.8.60/data/shoplist.png)
### 4.2.3 查询商店详情  若是查修理厂的详情,需要管理员在后台给用户授权才能访问
接口url:Message/Shop/queryShopDetail
***

上传参数（必填）：token,shopId(商店的id),address(客户端定位的地址，如广东省广州市天河区)
***

返回参数类型：json
***

返回数据格式：{result:{state,description},data:{}} 
***
部分返回参数说明：品牌数据都在data里,type(类型。0表示全部，1表示新车件，2拆车件，3修理厂)
***

返回数据说明：state等于1的时候表示成功，否则失败
***
![商店详情](http://119.29.8.60/data/shopd.png)
***

返回数据说明：state等于1的时候表示成功，否则失败
## 4.3 统计详情记录
### 4.3.1 查询统计列表  所有人可看
接口url:Message/Shop/queryRecordList
***

上传参数（必填）：pageIndex(页码，从0开始)，pageSize(每页显示条数)
***

返回参数类型：json
***

返回数据格式：{data,result}
***
返回数据说明：id,shop_id,shop_name（店名）,count(点击总次数)
***
![列表](http://119.29.8.60/data/recordlist.png)
### 4.3.2 查询统计记录详情  所有人可看（基于上一接口列表，查询具体某个商店的详情）
接口url:Message/Shop/queryRecordDetail
***

上传参数（必填）：shopId
***

返回参数类型：json
***

返回数据格式：{data,result}
***
返回数据说明：count(点击总次数)，client_click_time(点击商店详情开始时间,时间戳),client_address(客户端地址)
***
![详情](http://119.29.8.60/data/recordd.png)
## 4.4 版本升级
### 4.4.1 查询版本是否有升级
接口url:Message/Index/appUpdate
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
## 4.5 收藏
### 4.5.1 收藏档口或者修理厂
接口url:Message/Shop/collectShop
***

上传参数（必填）：token(用户已登录就要上传), imei（手机串号,必填）, shopId（商店id，必填）
***

返回参数类型：json
***

返回数据格式：{result}
***
返回数据说明：无
***
![详情](http://119.29.8.60/data/collectshop.png)
### 4.5.2 收藏店铺列表
接口url:Message/Shop/queryCollectList
***

上传参数（必填）：token(用户已登录就要上传), imei（手机串号，必填）
***

返回参数类型：json
***

返回数据格式：{result，data}
***
返回数据说明：无
***
![详情](http://119.29.8.60/data/collectlist.png)
### 4.5.3 取消收藏店铺
接口url:Message/Shop/cancelCollectShop
***

上传参数（必填）：token(登陆令牌), imei（手机串号，必填），shopId(商店id,必填)
***

返回参数类型：json
***

返回数据格式：{result，data}
***
返回数据说明：无
***
## 5 统计
### 5.1 上传拨打电话记录 (用户拨打电话时，同时上传记录)
接口url:Message/Index/postCallPhone
***

上传参数（必填）：shopId（商店id，必填）
***

返回参数类型：json
***

返回数据格式：{result，data}
***
返回数据说明：无
***
![详情](http://119.29.8.60/data/postcall.png)
### 5.2 上传每台手机的imei，以统计安装量
接口url:Message/Index/postImei
***

上传参数（必填）：imei（手机串号）
***

返回参数类型：json
***

返回数据格式：{result，data}
***
返回数据说明：无
***
![详情](http://119.29.8.60/data/postImei.png)