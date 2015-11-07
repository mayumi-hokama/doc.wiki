# Tips
#### z-indexが効かないとき

```
#header {
  z-index: 10;
}

↑これだけだと効かない場合

#header {
  position: relative;
  z-index: 10;
}
```

#### 横並びのBOX
- html
```
<div class="box plus-area">
  <div class="item">
    <div class="image">
      <img src="./images/natto_thum.jpg" alt="">
    </div>
    <p class="name">商品名商品名商品名あああ商品名商品名商品名商品名</p>
  </div>
	<div class="item">
    <div class="image">
      <img src="./images/natto_thum.jpg" alt="">
    </div>
    <p class="name">商品名商品名商品名商品名商品名商品名商品名商品名</p>
  </div>
	<div class="item">
    <div class="image">
      <img src="./images/natto_thum.jpg" alt="">
    </div>
    <p class="name">商品名商品名商品名商品名商品名商品名商品名</p>
  </div>
</div>
```

- css

 ```
 .box {
     display: box;
     display: -webkit-box;
     display: -moz-box;
     box-pack: start;
     -webkit-box-pack: start;
     -moz-box-pack: start;
     margin: 0 auto;
 }
 .plus-area .item {
    width: 30%;
    margin: 5px;
}
 ```

#### 画像をboxの中に収める
```
img {
    max-width: 100%;
    max-height: 100%;
}
```

#### 画像に画像を重ねる  
- html
```
<div class="share button-md">
  <a title="facebookでシェアする" href="http://www.facebook.com/sharer.php?u=http://choiplus.com&amp;t=究極のちょい足し" target="_blank">
    <img src="./images/bt_01.png">
    <img src="./images/icon_f_02.png" class="icon">
    <span class="btn-txt">おいしそう</span>
    <!-- カウント数　-->
    <span class="btn-cnt">1</span>
  </a>
</div>
```
- css
```
.share {
    position: relative;
    margin: 2% auto;
}
.button-md {
    min-height: 45px;
    color: #ffffff;
    background: url('../images/bt_01.png') no-repeat center center;
    width: 200px;
    background-size: contain;
}
.share .icon {
    width: 15%;
    position: absolute;
    top: 18%;
    left: 7%;
}
.btn-txt {
    position: absolute;
    top: 25%;
    left: 33%;
    font-weight: bold;
}
.btn-cnt {
    position: absolute;
    top: 25%;
    right: 5%;
    font-weight: bold;
}
```
