Leds are not working with mainline Debian kernel because the `armhf` kernel is not compiled with
```
CONFIG_GPIO_74X164=m
```

To re-compile the kernel in order to add the missing config follow the below instructions.

```

```


```
```

After reboot leds are availbale under `/sys/class/leds`.