# 应用场景
---

相应用户的点击事件，封装一个或一组操作命令，触发相应的业务逻辑。
**需要注意的是：button按钮代表着无状态。也就是他的作用只是触发某项操作，比如下载**

# 使用说明
---
## 文件依赖
> 预发环境，请使用预发地址：http://visual.proxy.taobao.org
### css 
```html
<link href="http://visual.youku.com/css/V0.3/common.css" rel="stylesheet" media="screen">
```
### javascript
```html
<script src="http://visual.youku.com/Public/V0.3/ds_base.js"></script>
<script src="http://visual.youku.com/Public/V0.3/ds_button.js"></script>
```
## 简单示例
```javascript
var btnprimary = $('#btn-primary').DS_button({
   text:'主要按钮',
   icon:{//添加icon
       style:'iconfont-ok',
       position:'left'
   }
});
btnprimary.onClick(
   function () {
     var text = btnprimary.text//text就是button的文本
     //TODO 业务操作
   }
);
```
[VIEW DEMO](http://visual.proxy.taobao.org/demo/ui/button.html)
### ICON
> 当组件设定==icon==属性时，button带有图标

##### 引入ICON样式文件：
```html
<link href="http://visual.youku.com/fonts/styles.css" rel="stylesheet" media="screen">
```
##### 使用
```javascript
var btnprimary = $('#btn-primary').DS_button({
   ...
   icon:{//添加icon
       style:'iconfont-ok',//icon样式
       position:'left'//icon位置  left or right 默认left
   }
});
```
* 样式：
<img src="https://private-alipayobjects.alipay.com/alipay-rmsdeploy-image/skylark/png/14777/da9760cd3da201ab.png" width = "100" height = "50" alt="图片名称" align=center />
##### 主要ICON类型

| 样式名称| 适用场景 | 图例 | 
| -------- | -------- |  -------- | 
| iconfont-edit  | 编辑   |![屏幕快照 2017-07-05 19.03.01.png](https://private-alipayobjects.alipay.com/alipay-rmsdeploy-image/skylark/png/14777/1d93f2aa60dcf37a.png)  | 
| iconfont-download  | 下载   |![屏幕快照 2017-07-05 19.05.29.png](https://private-alipayobjects.alipay.com/alipay-rmsdeploy-image/skylark/png/14777/cd39be2f6eb02857.png)  | 

# button组（DS_button_group）
---

** ==button组==就是如下图所示的将一组button放到一起，作为一组操作序列。其中的每个button，是通过addButton方法加入的一个个button 实例 **

![屏幕快照 2017-07-05 19.27.32.png](https://private-alipayobjects.alipay.com/alipay-rmsdeploy-image/skylark/png/14777/9bbd53e3dc9ebd41.png) 

## 示例

```javascript
var buttongroupmany = $('#btn-group-many').DS_button_group();
//通过addButton方法添加button组里面的每个button
buttongroupmany.addButton(new DS_button({
   text:'1'
})).addButton(new DS_button({
   text:'2'
})).addButton(new DS_button({
   text:'3'
}));
                    
```


## 方法
### 得到button实例

```javascript
/**
 * 根据索引得到button实例
 *
 * @param {Number} index 索引值，即是第几个button，从0开始
 * @return{Object} button实例
 */
function getButtonByIndex(index){}

/**
 * 得到所有button实例
 *
 * @return {Array}  button实例数组
 */
function getAllButtons(){}
```

#### 方法使用
```javascript
var buttongroup = $('#btn-group-many').DS_button_group();
buttongroup.addButton(...);

var buttoninstance = buttongroup.getButtonByIndex(2);

//下面就可以对得到的button实例进行业务操作
buttoninstance.onClick(function(){
   //TODO
});
```

