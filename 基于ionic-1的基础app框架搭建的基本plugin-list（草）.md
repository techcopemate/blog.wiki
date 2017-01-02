* 当基于ionic1搭建一款新的app基础框架时，建议具备如下基本插件：
* 1，该app应具备ionic1官方推荐的基本插件；
* 2，该app应使用最新的appversion、keyboard、spalshscreen、android-permissions、BarcodeScanner等插件（旧版本一直在出各种问题，不断在修复）；
* 3，该app的gitlab仓库最好能同时将www目录映射到一个nginx静态网站（无微网站和网页分享需求的app不必做此映射）；
* 4，该app在创建后应在七牛云具有自己的仓库，并内自动升级功能支持包括支持https的服务端空间和app下载页面（仅对安卓版和inhouse ios版，安卓版并应安装Android Apk Installer Plugin插件）；
* 5，该app同时拥有自己的api服务，提供至少独立的用户帐号认证基础数据库；
* 6，该app最好拥有自己的百度云短信验证模板，且对百度sms服务的调用应作为基础api服务之一；
* 7，该app若有分享和支付需求，应同时申请自有的微博应用号、微信公众号、支付宝帐号等；
* 8，该app默认应安装微信分享Wechat插件、微信认证、微信支付(可能和微信分享共用一个插件)、支付宝支付AlipayPlugin、微博分享SocialSharing等功能插件；
* 9，该app若有文件上传需求，则使用七牛上传服务插件qiniuUpload；
* 10，该app应支持app内剪贴板复制粘贴功能，使用cordova. Clipboard插件；
* 11，该app本地数据存储尽量使用Cordova sqlite storage plugin插件；
* 12，若该app有IM和push notification需求，尽量使用JMessage PhoneGap Plugin插件；
* 13，若该app有拍照、本地图片存储等需求，使用最新（包括beta版）的camera等插件；
* 14，考虑使用自动化构建工具在git提交新版本时自动生成最终的app下载页面相关内容，此自动化过程暂时做评估验证，简化app构建发布过程

* 综上，一款app应该在创建初始化时同时具备：
* a. 一个git仓库（包含部分自动化构建过程如发布www目录和生成静态下载页等）；
* b. 一个七牛云仓库（包含app下载静态html页和版本升级json）；
* c. 一个静态nginx网站（包含app用户协议说明、简介等内容）；
* d. 一个微信公众号（可能包含一个微网站，也可能是给app内分享url时提供landing pages provider）；
* e. 一个支付宝商户帐号（用于app内支付）；
* f. 一个微信支付商户帐号（用于app内支付和landing pages provider中的支付，以及可能的红包发放）；
* g. 一个微博应用帐号；
* h. 一个极光帐号或者应用appID/Key，用于启用jmessage/jpush和app用户行为数据采集分析服务等；
* i. 一个百度云sms短信服务帐号/应用appID/短信签名模板等
* j. 一个动态api服务（推荐使用基于node.js的loopback/strongloop api service，或早期快速php api服务实现等）并在其中集成微信支付回调、支付宝支付回调、短信验证、用户认证（api token）与资料管理、七牛云文件上传、jmessage服务端用户帐号数据打通等基础api服务
