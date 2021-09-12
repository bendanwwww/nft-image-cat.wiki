# 一、可行性分析
> > ### 1. 分析benyaminahmed的鲸鱼组成<br/>
&nbsp;&nbsp;&nbsp;&nbsp;一个鲸鱼最多由5部分组成:背景、身体、眼睛、帽子、嘴巴。<br/>
&nbsp;&nbsp;&nbsp;&nbsp;五个组件分别对应ps的五个图层, 每个图层的位置固定, 随机每个图层的种类并组合在一起即拼成一个完整的图片。<br/>
&nbsp;&nbsp;&nbsp;&nbsp;鲸鱼组件psd示例: https://github.com/bendanwwww/nft-image-cat/blob/main/wiki/whales.psd <br/>
<img src="https://github.com/bendanwwww/nft-image-cat/blob/main/wiki/1.png" width="430">
<img src="https://github.com/bendanwwww/nft-image-cat/blob/main/wiki/2.png" width="430">
<img src="https://github.com/bendanwwww/nft-image-cat/blob/main/wiki/3.png" width="430">
<img src="https://github.com/bendanwwww/nft-image-cat/blob/main/wiki/4.png" width="430">
<img src="https://github.com/bendanwwww/nft-image-cat/blob/main/wiki/5.png" width="430">
<img src="https://github.com/bendanwwww/nft-image-cat/blob/main/wiki/6.png" width="430">
<br/>
> > ### 2. 分析benyaminahmed的鲸鱼组件拼装流程<br/>
&nbsp;&nbsp;&nbsp;&nbsp;1) 为每个组件设置随机概率 每一项概率和为100<br/>
```
background = ["Blue", "Orange", "Purple", "Red", "Yellow"] 
background_weights = [30, 40, 15, 5, 10]

Base = ["Normal", "Zombie", "Ape"] 
base_weights = [30, 50, 20]

Eye = ["Eye Mask", "Green Eye Shadow", "Purple Eye Shadow", "Eye Mask", "Clown Eyes Green"] 
eye_weights = [20, 25, 20, 10, 25]

Headgear = ["Cap Forward", "Beanie", "APilot Helmete", "Do Rag"] 
headgear_weights = [30, 30, 20, 20]

Mouth = ["Cigarette", "Vape", "Cigarette", "Pipe", "Fez"] 
mouth_weights = [20, 20, 20, 20, 20]
```
&nbsp;&nbsp;&nbsp;&nbsp;2) 根据组件概率随机各部分组件<br/>
```
new_image = {}

new_image ["Background"] = random.choices(background, background_weights)[0]
new_image ["Base"] = random.choices(base, base_weights)[0]
new_image ["Eye"] = random.choices(eye, eye_weights)[0]
new_image ["Headgear"] = random.choices(headgear, headgear_weights)[0]
new_image ["Mouth"] = random.choices(mouth, mouth_weights)[0]
```
&nbsp;&nbsp;&nbsp;&nbsp;3) 生成 组件配置的metadata 和 图片唯一id(单调递增id)<br/>
```
${tokenId}_metadata.json
{
    "image": "img.png",
    "tokenId": 1,
    "name": "Weird Whales 1",
    "attributes": [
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
    ]
}
```
&nbsp;&nbsp;&nbsp;&nbsp;4) 组装图片<br/>
```
im1 = Image.open(f'./trait-layers/backgrounds/{background_files[item["Background"]]}.jpg').convert('RGBA')
im2 = Image.open(f'./trait-layers/base/{base_files[item["Base"]]}.png').convert('RGBA')
im3 = Image.open(f'./trait-layers/eye/{eye_files[item["Eye"]]}.png').convert('RGBA')
im4 = Image.open(f'./trait-layers/headgear/{headgear_files[item["Headgear"]]}.png').convert('RGBA')
im5 = Image.open(f'./trait-layers/mouth/{mouth_files[item["Mouth"]]}.png').convert('RGBA')

com1 = Image.alpha_composite(im1, im2)
com2 = Image.alpha_composite(com1, im3)
com3 = Image.alpha_composite(com2, im4)
com4 = Image.alpha_composite(com3, im5)

rgb_im = com4.convert('RGB')
file_name = "img.png"
rgb_im.save("./images/" + file_name)
```
# 二、整体流程
# 三、详细设计
* ##  cat image 组件组成
> > ### 1. cat image 原画<br/>
**TODO**
> > ### 2. cat image 组件<br/>
**TODO**
* ##  cat image 组件拼装流程
> > ### 1. 脚本提供的功能与使用方式<br/>
&nbsp;&nbsp;&nbsp;&nbsp;提供默认/自定义的组件文件位置、组装组件种类、组装组件数量功能, 通过命令行参数执行。<br/>
&nbsp;&nbsp;&nbsp;&nbsp;组装后图片输出目录为当前目录下out文件夹。<br/>
&nbsp;&nbsp;&nbsp;&nbsp;运行脚本之前请先安装PIL模块:<br/>
```
pip install Pillow
```
&nbsp;&nbsp;&nbsp;&nbsp;随后执行脚本即可, 例如: <br/>
```
python img_handler.py -p /Users/img -t background,headgear -n 100
```
&nbsp;&nbsp;&nbsp;&nbsp;以下为脚本可选参数: <br/>
| 命令行参数  | 参数含义 |  参数实例 |
| ------------- | ------------- | ------------- |
| -p, --path  | 组件目录 不传默认为当前目录下images文件夹  | -p /Users/lsy/person/img  |
| -t, --type  | 需要组装的组件种类, 多个类型逗号隔开, 图层顺序以传入顺序为准, 传入种类需和组件目录下组件文件夹名一致 必传参数  | -t background,headgear  |
| -c, --component  | 指定组件拼装, 多张组件逗号隔开, 图层顺序以传入顺序为准, 传入组件需和组件文件名一致 不传默认随机组装组件种类下的图片  | -c background01.png,headgear01.png  |
| -n, --number  | 组装组件数量, 当未指定组件拼装时起效  | -n 100  |
| -h, --help  | 展示所有参数种类及含义  | -h  |
* ##  发布nft流程
> > ### 1. 创建虚拟货币交易账号<br/>
&nbsp;&nbsp;&nbsp;&nbsp;打开chrome插件商店 https://chrome.google.com/webstore/search/metamask?hl=zh<br/>
&nbsp;&nbsp;&nbsp;&nbsp;搜索metamask下载, 并按步骤创建账户, 通过此平台可购买ETH<br/>
<img src="https://github.com/bendanwwww/nft-image-cat/blob/main/wiki/WX20210904-222237%402x.png" width="430">
<img src="https://github.com/bendanwwww/nft-image-cat/blob/main/wiki/WX20210904-222821%402x.png" width="430">
> > ### 2. 发布nft<br/>
&nbsp;&nbsp;&nbsp;&nbsp;网站: https://opensea.io/assets<br/>
&nbsp;&nbsp;&nbsp;&nbsp;可以在此网站上传图片并售卖(需支付一次性gas fee)<br/>
<img src="https://github.com/bendanwwww/nft-image-cat/blob/main/wiki/WX20210904-223438%402x.png" width="430">
<img src="https://github.com/bendanwwww/nft-image-cat/blob/main/wiki/WX20210904-223507%402x.png" width="430">
<img src="https://github.com/bendanwwww/nft-image-cat/blob/main/wiki/WX20210904-223539%402x.png" width="430">
<img src="https://github.com/bendanwwww/nft-image-cat/blob/main/wiki/WX20210904-223554%402x.png" width="430">


    