# 一、可行性分析
# 二、整体流程
# 三、详细设计
* ##  cat image 组件组成
> > ### 1. 分析benyaminahmed的鲸鱼组成<br/>
&nbsp;&nbsp;&nbsp;&nbsp;一个鲸鱼最多由5部分组成:背景、身体、眼睛、帽子、嘴巴。<br/>
&nbsp;&nbsp;&nbsp;&nbsp;五个组件分别对应ps的五个图层, 每个图层的位置固定, 将图层随机组合在一起即拼成一个完整的图片。<br/>
![](https://github.com/bendanwwww/nft-image-cat/blob/main/wiki/1.png)<br/>
![](https://github.com/bendanwwww/nft-image-cat/blob/main/wiki/2.png)<br/>
![](https://github.com/bendanwwww/nft-image-cat/blob/main/wiki/3.png)<br/>
![](https://github.com/bendanwwww/nft-image-cat/blob/main/wiki/4.png)<br/>
![](https://github.com/bendanwwww/nft-image-cat/blob/main/wiki/5.png)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;`"attributes": [
        {
            "trait_type": "Background",
            "value": "Yellow"
        },
        {
            "trait_type": "Base",
            "value": "Zombie"
        },
        {
            "trait_type": "Eye Accessory",
            "value": "Clown Eyes Green"
        },
        {
            "trait_type": "Headgear",
            "value": "Beanie"
        },
        {
            "trait_type": "Mouth Accessory",
            "value": "Cigarette"
        }
    ]`

> > ### 2. cat image 组件<br/>
* ##  cat image 组件拼装流程
* ##  发布nft流程
> > ### 1. 创建虚拟货币交易账号<br/>
&nbsp;&nbsp;&nbsp;&nbsp;打开chrome插件商店 https://chrome.google.com/webstore/search/metamask?hl=zh<br/>
&nbsp;&nbsp;&nbsp;&nbsp;搜索metamask下载, 并按步骤创建账户, 通过此平台可购买ETH<br/>
![](https://github.com/bendanwwww/nft-image-cat/blob/main/wiki/WX20210904-222237%402x.png)<br/>
&nbsp;&nbsp;&nbsp;&nbsp;<br/>
![](https://github.com/bendanwwww/nft-image-cat/blob/main/wiki/WX20210904-222821%402x.png)<br/>
> > ### 2. 发布nft<br/>
&nbsp;&nbsp;&nbsp;&nbsp;网站: https://opensea.io/assets<br/>
&nbsp;&nbsp;&nbsp;&nbsp;可以在此网站上传图片并售卖(需支付一次性gas fee)<br/>
![](https://github.com/bendanwwww/nft-image-cat/blob/main/wiki/WX20210904-223438%402x.png)<br/>
![](https://github.com/bendanwwww/nft-image-cat/blob/main/wiki/WX20210904-223507%402x.png)<br/>
![](https://github.com/bendanwwww/nft-image-cat/blob/main/wiki/WX20210904-223539%402x.png)<br/>
![](https://github.com/bendanwwww/nft-image-cat/blob/main/wiki/WX20210904-223554%402x.png)<br/>


    