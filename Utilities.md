# Utilities

## Functions

```c
bool dx_isDeviceAuthReady(void);
bool dx_isNetworkConnected(const char *networkInterface);
bool dx_isNetworkReady(void);
bool dx_isStringNullOrEmpty(const char *string);
bool dx_isStringPrintable(char *data);
bool dx_startThreadDetached(void *(daemon)(void *), void *arg, char *daemon_name);
char *dx_getCurrentUtc(char *buffer, size_t bufferSize);
int dx_stringEndsWith(const char *str, const char *suffix);
int64_t dx_getNowMilliseconds(void);
void dx_Log_Debug_Init(const char *buffer, size_t buffer_size);
void dx_Log_Debug(char *fmt, ...);
```
