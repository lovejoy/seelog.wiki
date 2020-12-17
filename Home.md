Welcome to the seelog wiki!

功能：

1. 和gin结合可以做traceid的功能
2. 编译时设置参数可以去除日志函数名中冗长的文件路径

用法：

1. vendor下删除 github.com/cihub/seelog
2. 用自己的包管理新增 github.com/lovejoy/seelog
3. 用ide replace all，把github.com/cihub/seelog替换成github.com/lovejoy/seelog
4. 真正开始用：

gin的结合：中间件中加个
```
func() {
	seelog.InitTraceIdWithId(c.Request.Header.Get("Traceid"))
        seelog.DeleteTraceId()
} 
比如
router.Use(func(c *gin.Context) {
	seelog.InitTraceIdWithId(c.Request.Header.Get("Traceid"))
	seelog.DeleteTraceId()
}})
```

go func 的结合

去除日志中的路径

在编译脚本中加入类似下面的逻辑
```
BuildDir="$(pwd)/src"
go install -ldflags "-X vendor/github.com/lovejoy/seelog.BuildDir=${BuildDir}" main
```
修改日志配置添加traceid和codepath
```
    <formats>
        <format id="main" format="[%Date %Time][%LEVEL][%TraceId][%CodePath:%Line] %Msg%n"/>
    </formats>