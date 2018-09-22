运行如下命令:

    $ make distclean
    $ make

编译成功完成后, 生成的样例程序在当前目录的`output/release/bin`目录下:

    $ tree output/release
    output/release
    ├── bin
    │   ├── coap-example
    │   ├── http-example
    │   ├── mqtt-example
    │   ├── mqtt_rrpc-example
    │   ├── ota_mqtt-example
    │   ├── sdk-testsuites
    │   ├── shadow-testsuites
    │   └── subdev-example
    ...
    ...