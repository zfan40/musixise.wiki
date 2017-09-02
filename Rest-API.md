**账户接口  account**
- api/user/register           注册
- api/user/authenticate   登录
- api/user/getInfo            获取个人信息  token
- api/user/updateInfo         更新个人信息  token
- api/user/authByAccessToken  社交账号授权
- api/user/detail/{id}        通过 UID 获取用户信息

**作品接口 work**
- api/work/create             新建作品
- api/work/getList            获取我的作品列表
- api/work/getListByUid/{id}  获取指定用户作品列表
- api/work/detail/{id}        获取作品详细信息
- api/work/updateStatus/{id}  更新作品状态 0remove 1public 2 private
- api/work/updatWork/{id}     更新作品信息

**收藏作品 favorite**
- api/favorite/addWork        收藏一个作品 (status,workId 其中status代表收藏还是取消收藏)
- api/favorite/getWorkList/:uid    获取作品收藏列表

**关注接口 follow**
- api/follow/add
follow的时候 0是follow 1是unfollow
返回的musixiser的时候 1是follow状态 0是未follow状态

  - new => api/follow/followers/:uid   获取某人的关注者列表
  - new => api/follow/followings/:uid   获取某人关注的列表

**图片上传 picture**
- api/picture/uploadPic  上传图片

