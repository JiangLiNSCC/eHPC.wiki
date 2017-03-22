# GET /api/file/\<machine>/\<path>
获取目录
# GET /api/file/\<machine>/\<path>？download=True
下载 ，通过异步调用， 服务器准备好需要下载的文件后，会返回 一个文件file_token , 可从 mc.data["output"] 获得，然后可以用 GET /api/file/\<machine>/\<file_token>？download=True 来获取。

# PUT /api/file/\<machine>/\<path>
上传

