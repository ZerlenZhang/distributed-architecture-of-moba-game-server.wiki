# **Debug模块目前提供日志持久化打印功能**
## Debug.LogInit(str,str,boolean)
args: 日志所在相对路径，日志文件前缀，是否打印到控制台

`Debug.LogInit("logger","gateway",true);`

## Debug.Log(str,...)
args: 【不定参数】任何类型

`Debug.Log(arg1,arg2,...); // 等同于print`

## Debug.LogWarning(str,...)
args: 【不定参数】任何类型

`Debug.LogWarning(arg1,arg2,...); `

## Debug.LogError(str,...)
args: 【不定参数】任何类型

`Debug.LogError(arg1,arg2,...); `
