
# log using logrus
>Here we define our logger in `pkg/logger`

## Logger init
>See `pkg/logger.go`
Here we init() a new logrus object, `log`.
`Log` will define few logrus.Entry for different logger format, other module just need to call these logrus.Entry object to output their log.

### Set log level
>Log Level: TRACE < DEBUG < INFO < WARN < ERROR < FATAL < PANIC

For example, if you set `loglevel` to ERROR, then your logger with Info (logger.Infoln()) will not output

### Output log
```=go
// <logger.Entry>.<LogLevel>("Word")
InitLog.Infoln("Logger init success")
```

## Support
1. [logrus.Entry function](https://pkg.go.dev/github.com/sirupsen/logrus#Entry)
2. [Log in Gin framework](https://ithelp.ithome.com.tw/articles/10280560)