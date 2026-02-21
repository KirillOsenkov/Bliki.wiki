PerfView has a way to record all managed exceptions in all processes system-wide thanks to the .NET ETW provider.

Download perfview.exe and ensure it is on the PATH:
https://github.com/microsoft/perfview/releases/latest

From **admin command prompt**:

start recording:
```
PerfView start /NoGui /AcceptEULA /TrustPdbs /KernelEvents:Process,ImageLoad /ClrEvents:Binder,Loader,Exception,Jit,JittedMethodILToNativeMap,Stack /ClrEventLevel:Informational /NoNGenRundown /LogFile:perfview-start.log Trace.etl
```

stop recording:
```
PerfView stop /NoGui /AcceptEULA /NoView /Zip /LogFile:perfview-stop.log
```