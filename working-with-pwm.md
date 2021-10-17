# Working with GPIO

---

## Examples

[Code example, working with PWM](https://github.com/Azure-Sphere-DevX/AzureSphereDevX.Examples/tree/master/pwm_example)

---

## Functions

```c
bool dx_pwmSetDutyCycle(DX_PWM_BINDING *pwmBinding, uint32_t hertz, uint32_t dutyCyclePercentage);
bool dx_pwmStop(DX_PWM_BINDING *pwmBinding);
bool dx_pwmOpen(DX_PWM_BINDING *pwmBinding);
void dx_pwmSetOpen(DX_PWM_BINDING **pwmSet, size_t pwmSetCount);
```

## Structures

PWM binding structure.

```c
typedef struct DX_PWM_CONTROLLER
{
    int fd;
    PWM_ControllerId controllerId;
    bool initialized;
    char *name;
} DX_PWM_CONTROLLER;

typedef struct DX_PWM_BINDING
{
    DX_PWM_CONTROLLER *pwmController;
    PWM_ChannelId channelId;
    PwmPolarity pwmPolarity;
    char *name;
} DX_PWM_BINDING;
```

---

## Usage


The following example declares a PWM controller and three PWM LEDs that use the same PWM Controller.


```c
static DX_PWM_CONTROLLER pwm_rgb_controller = {.controllerId = PWM_RGB_CONTROLLER, .name = "PWM RBG Controller"};

static DX_PWM_BINDING pwm_led_red = {.pwmController = &pwm_rgb_controller, .channelId = 0, .name = "pwm red led"};
static DX_PWM_BINDING pwm_led_green = {.pwmController = &pwm_rgb_controller, .channelId = 1, .name = "pwm green led"};
static DX_PWM_BINDING pwm_led_blue = {.pwmController = &pwm_rgb_controller, .channelId = 2, .name = "pwm green led"};
```

```c
static DX_GPIO_BINDING *gpio_bindings[] = {&gpio_network_led, &gpio_button_b};
```

