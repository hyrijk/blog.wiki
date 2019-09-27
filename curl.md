### curl: (2) Failed Initialization
https://stackoverflow.com/questions/20331418/curl-2-failed-initialization

使用了系统自带的低版本 libcurl，编译的时候需要加上 --disable-shared 选项禁止使用系统自带的 libcurl 