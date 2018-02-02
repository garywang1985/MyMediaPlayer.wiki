# 1. 常量定义
## 1.1 错误码定义
当出现如下定义的错误类型时，表示当前播放遇到了严重的bug，播放将无法继续。此时当前播放需要关闭然后进行调查或者尝试重试播放。这些错误类型都是通过OnErrorListener.onError()回调函数返回。

`public static final int MEDIA_ERROR_SOURCE_UNSUPPORTED_SCHEME =100001`
不支持的流媒体协议

`public static final int MEDIA_ERROR_SOURCE_NETWORK_CONNECTFAIL = 100002`
网络连接失败(建立TCP连接失败)

`public static final int MEDIA_ERROR_SOURCE_STREAM_OPEN = 100003`
打开流媒体失败

`public static final int MEDIA_ERROR_SOURCE_STREAM_SEEK = 100004`
Seek流媒体失败

public static final int MEDIA_ERROR_SOURCE_DATARECEIVE_TIMEOUT = 100005
数据接收超时(比如: 30秒未收到任何数据)

public static final int MEDIA_ERROR_SOURCE_FORMAT_UNSUPPORTED = 100006
文件格式不支持(比如flv)

public static final int MEDIA_ERROR_SOURCE_FORMAT_MALFORMED = 100007
播放列表文件格式不对(比如m3u8格式无法识别)

public static final int MEDIA_ERROR_SOURCE_DNS_RESOLVE = 100008
DNS解析错误

public static final int MEDIA_ERROR_SOURCE_DNS_RESOLVE_TIMEOUT = 100009
DNS解析超时

public static final int MEDIA_ERROR_SOURCE_NETWORK_CONNECTIMEOUT = 100010
网络连接超时(在一定长的时间内没有连接成功，也没有收到任何错误)

public static final int MEDIA_ERROR_SOURCE_DATARECEIVE_FAIL = 100011
数据接收错误(接收数据过程中收到了服务器报的错误)

public static final int MEDIA_ERROR_SOURCE_DATASEND_TIMEOUT = 100012
数据(网络请求)发送超时

public static final int MEDIA_ERROR_SOURCE_DATASEND_FAIL = 100013
数据（网络请求）发送失败

public static final int MEDIA_ERROR_SOURCE_DATAERROR_HTML = 100014
接收到的数据为html网页，而不是媒体数据，请求被劫持或者服务器返回鉴权页面之类

public static final int MEDIA_ERROR_SOURCE_BUFFER_TIMEOUT = 100015
表示缓冲超时，用来控制允许的缓冲等待时间，超时后停止播放。
假设timeoutVal为超时时间, 单位毫秒，所设值小于1秒时, 按1秒计
以进入缓冲状态为起始计时时间, 在所指定时间内如果未完成缓冲, 则触发超时通知并转换播放器状态为停止态, 以下情况例外:
1) timeoutVal时间内完成缓冲, 则取消超时
2) timeoutVal时间内APP调用seekTo接口进行跳转操作时, 重新计时
3) timeoutVal时间内发生其它严重错误(即onError抛出的消息)
4) timeoutVal时间内APP调用setConfig(BUFFERING_TIMEOUT_ID, 0)取消限时
5) timeoutVal时间内APP调用stop接口停止播放, 或者reset/release等接口释放播放器实例

public static final int MEDIA_ERROR_SOURCE_DATARECEIVE_NOBODY =100016
表示在请求数据的过程中，http服务器返回的数据为空

public static final int MEDIA_ERROR_SOURCE_SEEK_BEYONDFILESIZE =100017
表示seek的时间点超出了实际可播放的长度，实际可播放长度小于文件总长度的情况(比如flv可试看5分钟的场景，5分钟的实际可播放长度小于文件总长度)

常量值位于100400~100599区间内的定义表示为HTTP返回的状态码
HTTP服务器返回的错误值(比如100404表示收到了HTTP 404错误)

public static final int MEDIA_ERROR_PLAYER_DISPLAY_INIT_FAILED = 200001
渲染器创建失败

public static final int MEDIA_ERROR_PLAYER_NOAUDIO_VIDEOUNSUPPORT = 200002
媒体数据中没有audio同时video格式不支持

public static final int MEDIA_ERROR_PLAYER_NOVIDEO_AUDIOUNSUPPORT = 200003
媒体数据中没有video同时audio格式不支持

public static final int MEDIA_ERROR_PLAYER_AVCODEC_UNSUPPORT = 200004
媒体数据中有video和audio，但是Video和audio格式都不支持

public static final int MEDIA_ERROR_PLAYER_OPERATION_CANNOTEXECUTE = 200005
当前操作无法执行，比如player初始化失败，app调用play就会通知app该操作无法执行

public static final int MEDIA_ERROR_PLAYER_AVCODEC_AUDIOUNSUPPORT = 200006
媒体数据中有video和audio，但是audio格式不支持

public static final int MEDIA_ERROR_PLAYER_AVCODEC_VIDEOUNSUPPORT= 200007
媒体数据中有video和audio，但是Video格式不支持

public static final int LICENSE_ERR                               = 8000
鉴权出错返回值识别标志，具体错误值查看参数extra，错误码的定义即2.2.5

2.2.2. 提示性信息定义
提示性信息用于通知调用者播放过程中的一些重要状态的变化，以便调用者进行一些友好性的处理，增强用户体验，这些信息通过OnInfoListener.onInfo()回调函数返回。

public static final int MEDIA_INFO_UNKNOWN = 1
未知的media info信息

public static final int MEDIA_INFO_BUFFERING_START = 701
开始缓冲数据，此时播放会临时暂停

public static final int MEDIA_INFO_BUFFERING_END = 702
数据缓冲结束，播放继续

public static final int MEDIA_INFO_NOT_SEEKABLE = 801
当前播放无法进行seek操作(比如直播)

public static final int MEDIA_INFO_RENDERING_START = 900
播放开始进行第一帧数据的渲染

2.2.3. 警示性信息定义
警示性信息用于通知调用者播放过程中出现了某种不期望出现的错误，但是这种错误不是致命的，不会导致播放引擎无法继续运行。这种情况下通过警示性信息通知调用者，由调用者自己来判断是否要停止播放或者采取其它处理措施。这些信息通过OnInfoListener.onInfo()回调函数返回。

public static final int MEDIA_INFO_SPLITTER_NOVIDEO = 32769(0x8001)
媒体数据中没有video

public static final int MEDIA_INFO_SPLITTER_NOAUDIO = 32770(0x8002)
媒体数据中没有audio

public static final int MEDIA_INFO_VCODEC_DECODE_ERROR = 12297(0x3009)
Video解码失败，audio正常

public static final int MEDIA_INFO_ACODEC_DECODE_ERROR = 12293(0x3005)
Audio解码失败，video正常

public static final int LICENSE_INFO                  = 8001
鉴权警示返回值识别标志，具体错误值查看参数extra，错误码的定义即2.2.5

2.2.4. Config Type
Config type是用来对播放引擎进行一些特殊设置来启用一些附加的功能，使用setConfig()函数进行参数设置。

public static final int CONFIG_NETWORK_CONNECT_TIMEOUT = 0x50000F2
设置网络连接超时时间，单位是秒

public static final int CONFIG_NETWORK_RECEIVE_TIMEOUT = 0x50000F3
设置数据接收超时时间，单位是秒

public static final int CONFIG_NETWORK_RECONNECT_COUNT = 0x50000F4
设置连接失败后的重试次数，比如设置1表示当网络连接失败后会自动重新尝试再连接1次
2.2.5. 鉴权返回值
以下带有DISABLE的是禁止运行,通知给OnError
public static final int LICENSE_ERR_DISABLE_APP_NAME 	        = 1;
appname不一致

public static final int LICENSE_ERR_DISABLE_AUTHENTICATE_FAIL      = 2
鉴权验证不通过

public static final int LICENSE_ERR_DISABLE_INVALID_PARAM 		  = 3;
鉴权账号信息无设置，或其中某个为空 

public static final int LICENSE_ERR_DISABLE_PARAMETER_DISACCORD     = 4;
同app里存在多个SDK,但是鉴权的账号信息不一致

public static final int LICENSE_ERR_DISABLE_DIRECTORY_ERR 		   = 5;
目录错误（极少）

public static final int LICENSE_ERR_DISABLE_MEM_NOT_ENOUGH 	    = 6;
内存不足

public static final int LICENSE_ERR_DISABLE_SDK_PLANTFORM_NO_SUPPORT = 7;
平台不支持

public static final int LICENSE_ERR_DISABLE_SDK_NO_EXITS 		    = 8;
无该SDK信息

public static final int LICENSE_ERR_DISABLE_NO_UPDATE 	           = 11;
试用n天后，鉴权信息无更新（极少出现）

public static final int LICENSE_ERR_DISABLE_NETWORK 		           = 12;
试用n天后，由于网络错误，鉴权信息没更新成功

public static final int LICENSE_ERR_DISABLE_DATA_FORMAT 	          = 13;
试用n天后，成功更新鉴权信息，但是格式错误（极少出现）


以下带有ENABLE的是允许运行，但是带有水印,通知给OnInfo
public static final int LICENSE_INFO_ENABLE_NO_UPDATE               = 21	
试用n天内，鉴权信息无更新（极少出现）

public static final int LICENSE_INFO_ENABLE_NETWORK 			= 22;	
试用n天内，由于网络错误，鉴权信息没更新成功

public static final int LICENSE_INFO_ENABLE_DATA_FORMAT 		= 23;
试用n天内，license数据格式错误，极少出现

public static final int LICENSE_INFO_ENABLE_SDK_EXPIREDATE 	       = 31;	
鉴权信息表示，该SDK已经过期30天
