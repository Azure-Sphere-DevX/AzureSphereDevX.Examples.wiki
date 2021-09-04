# Application Termination

## Enums

The following exit code enums are defined in the dx_exit_codes.h file.

```c
typedef enum {
	DX_ExitCode_Success = 0,
	DX_ExitCode_TermHandler_SigTerm = 254,
	DX_ExitCode_Main_EventLoopFail = 253,
	DX_ExitCode_Missing_ID_Scope = 252,

	DX_ExitCode_Open_Peripheral = 251,
	DX_ExitCode_OpenDeviceTwin = 250,
	DX_ExitCode_AzureCloudToDeviceHandler = 249,
	DX_ExitCode_InterCoreHandler = 248,
	DX_ExitCode_ConsumeEventLoopTimeEvent = 247,
	DX_ExitCode_Gpio_Read = 246,
	DX_ExitCode_InterCoreReceiveFailed = 245,
	DX_ExitCode_PnPModelJsonMemoryAllocationFailed = 244,
	DX_ExitCode_PnPModelJsonFailed = 243,
	DX_ExitCode_IsButtonPressed = 242,
	DX_ExitCode_ButtonPressCheckHandler = 241,
	DX_ExitCode_Led2OffHandler = 240,

	DX_ExitCode_MissingRealTimeComponentId = 239,

	DX_ExitCode_Validate_Hostname_Not_Defined = 238,
    DX_ExitCode_Validate_ScopeId_Not_Defined = 237,
	DX_ExitCode_Validate_Connection_Type_Not_Defined = 236,

	DX_ExitCode_Gpio_Not_Initialized = 235,
	DX_ExitCode_Gpio_Wrong_Direction = 234,
	DX_ExitCode_Gpio_Open_Output_Failed = 233,
	DX_ExitCode_Gpio_Open_Input_Failed = 232,
	DX_ExitCode_Gpio_Open_Direction_Unknown = 231,

	DX_ExitCode_UpdateCallback_UnexpectedEvent = 230,
	DX_ExitCode_UpdateCallback_GetUpdateEvent = 229,
	DX_ExitCode_UpdateCallback_DeferEvent = 228,
	DX_ExitCode_UpdateCallback_FinalUpdate = 227,
	DX_ExitCode_UpdateCallback_UnexpectedStatus = 226,
	DX_ExitCode_SetUpSysEvent_RegisterEvent = 225

} ExitCode;
```


## Functions

```c
void dx_registerTerminationHandler(void);
void dx_terminationHandler(int signalNumber);
void dx_terminate(int exitCode);
bool dx_isTerminationRequired(void);
int dx_getTerminationExitCode(void);
```

## Example

```c
static void LedOffToggleHandler(EventLoopTimer* eventLoopTimer) {
    if (ConsumeEventLoopTimerEvent(eventLoopTimer) != 0) {
        dx_terminate(DX_ExitCode_ConsumeEventLoopTimeEvent);
        return;
    }
    dx_gpioOff(&led);
}
```

```c
int main(void)
{
    dx_registerTerminationHandler();
    InitPeripheralsAndHandlers();

    // Main loop
    while (!dx_isTerminationRequired())
    {
        int result = EventLoop_Run(dx_timerGetEventLoop(), -1, true);
        // Continue if interrupted by signal, e.g. due to breakpoint being set.
        if (result == -1 && errno != EINTR)
        {
            dx_terminate(DX_ExitCode_Main_EventLoopFail);
        }
    }

    ClosePeripheralsAndHandlers();
    Log_Debug("Application exiting.\n");
    return dx_getTerminationExitCode();
}
```