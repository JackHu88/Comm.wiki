<!DOCTYPE html>
<html style="font-size: 345%;">

	<head>
		<meta http-equiv="Content-Type" content="text/html; charset=utf-8">
		<meta name="viewport" content="width=device-width, initial-scale=1">
		<title></title>
		<link type="text/css" rel="stylesheet" href="http://d1store.cn/Themes/Default/bootstrap.css">
		<link type="text/css" rel="stylesheet" href="http://d1store.cn/Themes/Default/glide.css">
		<link type="text/css" rel="stylesheet" href="http://d1store.cn/Themes/Default/style.css">
		<link type="text/css" rel="stylesheet" href="http://d1store.cn/Themes/Default/online.css">
		<script language="javascript" src="http://d1store.cn/JS/jquery.min.js" type="text/javascript"></script>
		<script language="javascript" src="http://d1store.cn/JS/bootstrap.js" type="text/javascript"></script>
		<script language="javascript" src="http://d1store.cn/JS/jquery.glide.js" type="text/javascript"></script>

		<style>
			html {
				font-family: PingFangSC-Light, helvetica, Heiti SC, Microsoft YaHei, sans-serif!important;
				-webkit-text-size-adjust: 100%;
				-moz-text-size-adjust: 100%;
				-ms-text-size-adjust: 100%;
				text-size-adjust: 100%;
				font-size: 366.211%;
			}
			
			body {
				position: relative;
				font-size: 14px;
				background: #f4f4f4;
			}
			
			.g-doc {
				position: relative;
				margin: 0 auto;
				/*width: 7.5rem;*/
				width:100%;
				background: #f4f4f4;
				overflow-x: hidden
			}
			
			.g-wrap {
				position: relative;
				width: 100%;
			}
			
			.m-wrap2 {
				padding: .28rem .3rem .5rem;
				background: #fff;
				-webkit-box-sizing: border-box;
				box-sizing: border-box;
			}
			
			.m-wrap2 .u-topic-tlt {
				font-size: .36rem;
				color: #333;
				line-height: .38rem
			}
			
			.m-author {
				vertical-align: middle;
				font-size: 0;
				margin-top: .22rem;
				float: none;
			}
			
			.m-author .u-headpic {
				position: relative;
				width: .48rem;
				height: .48rem;
				border-radius: 50%;
				margin-right: .17rem;
				vertical-align: middle;
				display: inline-block;
				-webkit-box-sizing: border-box;
				box-sizing: border-box
			}
			
			.m-author .u-headpic:after {
				content: "";
				position: absolute;
				left: -50%;
				right: -50%;
				top: -50%;
				bottom: -50%;
				border: 1px solid #dbdbdb;
				border-radius: 50%;
				-webkit-transform: scale(.5);
				-ms-transform: scale(.5);
				transform: scale(.5)
			}
			
			.m-author .u-headpic .headpic {
				width: 100%;
				height: 100%;
				display: block;
				border-radius: 50%
			}
			
			.m-author .u-nickname {
				color: #333;
				font-size: .28rem;
				line-height: .32rem;
				display: inline-block;
				vertical-align: middle
			}
			
			.m-topic-detail {
				margin-top: .2rem;
				text-align: left
			}
			
			.m-topic-detail .u-detail {
				font-size: .28rem;
				color: #333;
				line-height: .44rem;
				margin-top: .23rem;
				text-align: justify
			}
			
			.m-wrap5 {
				-webkit-box-sizing: border-box;
				box-sizing: border-box;
				display: none
			}
			
			.m-goods-gather {
				position: relative;
				background: #fff;
				padding-top: .2rem
			}
			
			.m-goods-gather:before {
				content: "";
				position: absolute;
				left: 0;
				top: 0;
				width: 100%;
				height: 1px;
				background: #d9d9d9;
				-webkit-transform: scaleY(.5);
				-ms-transform: scaleY(.5);
				transform: scaleY(.5)
			}
			
			.m-goods-list {
				z-index: 0;
				text-align: left;
				font-size:0;
			}
			
			.m-goods-item,
			.m-goods-list {
				position: relative;
				overflow: hidden
			}
			
			.m-goods-item {
				vertical-align: top;
				display: inline-block;
				width: 16.5%;
				padding: .2rem .1rem .13rem .2rem;
				-webkit-box-sizing: border-box;
				box-sizing: border-box
			}
			
			/*.m-goods-item:nth-child(2n) {
				padding: .2rem .2rem .13rem .1rem
			}*/
			
			.m-goods-con {
				display: block;
				position: relative;
				-webkit-tap-highlight-color: transparent
			}
			
			.m-goods-con .m-status-box {
				width: 100%;
				padding: .15rem 0 0 .1rem;
				/*height: .3rem;*/
				height: 25px;
				text-align: left;
				vertical-align: middle;
				font-size: 0;
				overflow: hidden
			}
			
			.m-goods-con .u-status {
				margin: 0 .06rem 1rem;
				display: inline-block;
				font-size: .2rem;
				line-height: .24rem;
				color: #fff;
				padding: .04rem .16rem .02rem;
				border-radius: .04rem;
				vertical-align: middle
			}
			
			.m-goods-con .u-status:first-child {
				margin-left: 0
			}
			
			.m-goods-con .u-status.presale {
				background: #dea34c
			}
			
			.m-goods-con .u-status.empty {
				background: #b4b4b4
			}
			
			.m-goods-con .u-status.newItem {
				background: #cbb693
			}
			
			.m-goods-con .u-status.hot {
				background: #e57b7b
			}
			
			.m-goods-con .u-status.activity,
			.m-goods-con .u-status.gradientPrice {
				background: #dea34c
			}
			
			.m-goods-con .u-pic {
				position: relative;
				/*width: 3.44rem;
				height: 3.44rem;*/
				width:100%;
				background-color: #f4f4f4;
				border-top-left-radius: .04rem;
				border-top-right-radius: .04rem;
				overflow: hidden
			}
			
			.m-goods-con .u-pic .pic {
				display: block;
				/*width: 3.44rem;
				height: 3.44rem*/
				width:100%;
			}
			
			.m-goods-con .u-pic .tag {
				position: absolute;
				width: 1.44rem;
				height: 1.44rem;
				line-height: 1.44rem;
				background: rgba(51, 51, 51, .6);
				text-align: center;
				font-size: .32rem;
				color: #fff;
				left: 50%;
				top: 50%;
				margin: -.72rem 0 0 -.72rem;
				border-radius: 50%
			}
			
			.m-goods-con .u-desc {
				/*height: .29rem;*/
				line-height: .29rem;
				padding: .2rem;
				background: #f1ece2;
				color: #9f8a60;
				font-size: .24rem;
				overflow: hidden;
				text-overflow: ellipsis;
				letter-spacing: 0;
				white-space: nowrap;
				border-bottom-left-radius: .04rem;
				border-bottom-right-radius: .04rem
			}
			
			.m-goods-con .u-detail {
				padding: .2rem .1rem 0;
				text-align: left
			}
			
			.m-goods-con .u-detail .name {
				margin: 0 0 .08rem;
				color: #333;
				font-size: .28rem;
				line-height: .32rem;
				white-space: nowrap;
				overflow: hidden;
				text-overflow: ellipsis
			}
			
			.m-goods-con .u-detail .price-box {
				line-height: .3rem;
				height: .34rem
			}
			
			.m-goods-con .u-detail .price-box .price {
				color: #ab2b2b;
				font-size: .28rem;
				line-height: .34rem;
				font-family: PingFangSC-Regular;
				margin-left: -.07rem
			}
			
			.m-goods-con .u-detail .price-box .price:before {
				content: "¥";
				display: inline-block
			}
			
			.m-goods-con .u-detail .price-box .tip {
				color: #666;
				font-size: .22rem;
				margin-left: .1rem;
				line-height: .34rem;
				text-decoration: line-through
			}
			
			.m-goods-con .u-specification {
				position: absolute;
				top: .1rem;
				left: .1rem;
				color: #b4a078;
				border: .005rem solid #b4a078;
				padding: .12rem .01rem;
				width: .24rem;
				font-size: .2rem;
				line-height: .22rem;
				border-radius: .04rem;
				text-align: center
			}
			
			.m-swipe-wrap {
				width: 6.9rem;
				height: 6.9rem;
				border-radius: .04rem;
				overflow: hidden;
				margin: .16rem auto 0
			}
			
			.m-swipe-wrap .swiper-container {
				height: 6.9rem
			}
			
			.m-topicComments {
                padding-top: .2rem;
                background-color: #f4f4f4
            }

            .m-topicComments-container {
                background: #fff
            }

            .m-topicComments-container .m-topicComments-hd {
                position: relative;
                margin-left: .3rem
            }

            .m-topicComments-container .m-topicComments-hd:after {
                content: "";
                position: absolute;
                left: 0;
                bottom: 0;
                width: 100%;
                background: #d9d9d9;
                height: 1px;
                -webkit-transform: scaleY(.5);
                -ms-transform: scaleY(.5);
                transform: scaleY(.5)
            }

            .m-topicComments-container .m-topicComments-hd .u-inner {
                height: .9rem;
                zoom:1}

            .m-topicComments-container .m-topicComments-hd .u-inner .text {
                float: left;
                font-size: .28rem;
                line-height: .9rem;
                color: #333
            }

            .m-topicComments-container .m-topicComments-hd .u-inner .btn-add-comment {
                position: absolute;
                top: .25rem;
                right: .3rem;
                width: .33rem;
                height: .32rem;
                background: url(//yanxuan.nosdn.127.net/14889607903520259.png) 50% 50% no-repeat;
                background-size: 98%;
                -webkit-tap-highlight-color: transparent
            }

            .m-topicComments-container .m-topicComments-bd {
                position: relative
            }

            .m-topicComments-container .m-topicComments-bd .u-noComments {
                text-align: center;
                height: 2.86rem
            }

            .m-topicComments-container .m-topicComments-bd .u-noComments .icon-no-comment {
                display: block;
                margin: .45rem auto .18rem;
                width: 1.11rem;
                height: 1.25rem;
                background: url(//yanxuan.nosdn.127.net/14889607905970260.png) 50% 50% no-repeat;
                background-size: 100%
            }

            .m-topicComments-container .m-topicComments-bd .u-noComments .txt {
                font-size: .28rem;
                color: #7f7f7f
            }

            .m-commentlist {
                padding-left: .3rem
            }

            .m-comment {
                position: relative;
                padding-bottom: .24rem
            }

            .m-comment:not(:last-child):after {
                content: "";
                background-color: #d9d9d9;
                position: absolute;
                left: 0;
                bottom: 0;
                height: 1px;
                width: 100%;
                -webkit-transform: scaleY(.5);
                -ms-transform: scaleY(.5);
                transform: scaleY(.5)
            }

            .m-comment .m-comment-hd {
                padding: .32rem 0 .26rem;
                -webkit-box-pack: justify;
                box-pack: justify;
                -webkit-justify-content: space-between;
                -ms-flex-pack: justify;
                justify-content: space-between
            }

            .m-comment .m-comment-hd,.m-comment .m-comment-hd .u-left {
                display: -webkit-box;
                display: -webkit-flex;
                display: -ms-flexbox;
                display: flex;
                -webkit-align-items: center;
                -webkit-box-align: center;
                -ms-flex-align: center;
                align-items: center
            }

            .m-comment .m-comment-hd .u-left {
                zoom:1}

            .m-comment .m-comment-hd .u-left:after {
                content: "";
                clear: both;
                visibility: hidden;
                height: 0;
                overflow: hidden
            }

            .m-comment .m-comment-hd .u-left .avatar {
                display: inline-block;
                width: .64rem;
                height: .64rem;
                border-radius: 50%;
                margin-right: .16rem;
                overflow: hidden
            }

            .m-comment .m-comment-hd .u-left .name {
                color: #333;
                font-size: .28rem;
                margin-right: .12rem
            }

            .m-comment .m-comment-hd .u-left .icon {
                display: inline-block;
                width: .28rem;
                height: .28rem;
                background: url(https://yanxuan.nosdn.127.net/15283390286476417.png) no-repeat;
                background-size: 1.68rem .28rem;
                background-position: 0 -.28rem
            }

            .m-comment .m-comment-hd .u-left .icon.icon-v0 {
                background: none
            }

            .m-comment .m-comment-hd .u-left .icon.icon-v1 {
                background-position: 0 0
            }

            .m-comment .m-comment-hd .u-left .icon.icon-v2 {
                background-position: -.28rem 0
            }

            .m-comment .m-comment-hd .u-left .icon.icon-v3 {
                background-position: -.56rem 0
            }

            .m-comment .m-comment-hd .u-left .icon.icon-v4 {
                background-position: -.84rem 0
            }

            .m-comment .m-comment-hd .u-left .icon.icon-v5 {
                background-position: -1.12rem 0
            }

            .m-comment .m-comment-hd .u-left .icon.icon-v6 {
                background-position: -1.4rem 0
            }

            .m-comment .m-comment-hd .u-right {
                padding-right: .3rem
            }

            .m-topicComments-container .m-topicComments-hd .u-inner .btn-add-comment:active {
                background-image: url(//yanxuan.nosdn.127.net/14889607906990261.png)
            }

            .m-comment .m-comment-hd .u-right .thumbsUpNum {
                vertical-align: bottom;
                margin: 0 .1rem .02rem 0;
                font-size: .24rem;
                line-height: .26rem;
                color: #7f7f7f
            }

            .m-comment .m-comment-hd .u-right .icon-thumbsUp {
                display: inline-block;
                width: .4rem;
                height: .4rem;
                background: url(data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACgAAAAoCAAAAACpleexAAABNUlEQVQ4y73UwUsCQRQG8P1rP9fVSImWwA1CqQgPURDkTWITqkNbXfRQhwiKDl0EwSSKDksRYmiFtbtOzrYrsuW+h4e+w3ww8zsNb0YRzChTwsF5PqlXejTchYzRpWAT6auvxwJ2KGjCGq7PyFBwFS1ZKlwC6ujImkebgLP4kLWGBgEzeJd1hAoBDdiy7ESqHQ83cON3CZteLLRw4PdrFmU3Dt5iMbj5NIp2FDrVfAqj3P/st3So29e2OwadIsazFxz0TC3c0iwf1qDX++KPdM5yofRhAXUxKcBoVUQWbzy4hDseNFHjwUts8eAL5gYsOBzCJx4s4YIHT1HmwQcYPOjNoMuCYj0YVxKeYJ8HG1jhwb6a/GRBsTxp0qKwioWmx4GR1/ArWgiFc5xLxLhDMf3X/J/wG8ARlk4IVyR9AAAAAElFTkSuQmCC) 50% 50% no-repeat;
                background-size: 100%;
                vertical-align: middle;
                -webkit-tap-highlight-color: transparent
            }

            .m-comment .m-comment-hd .u-right .icon-thumbsUp.f-active {
                background-image: url(data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACgAAAAoCAMAAAC7IEhfAAAABGdBTUEAALGPC/xhBQAAAAFzUkdCAK7OHOkAAAAgY0hSTQAAeiYAAICEAAD6AAAAgOgAAHUwAADqYAAAOpgAABdwnLpRPAAAADxQTFRFtCgtuTU6wlBU7MnKvkJG2ZGU04CD/////vv7ti0yxlpe3Z2fyWRn+vDx8tna9uXm5LCy0Xp9zW9y6L2+yv2RrQAAAK5JREFUOMu91MkOwyAMBFATlhgIZPn/jy1NIYmiFo9aqXPhwBNcxqYRDH0Ll8Ebl2To6BmTJKjplVWCrkIlwVAhsQBNg7MAVYMahQ792s99ODVIE3ehPSCt3IP6hBTyHXIcPL3LtmS+QA4kxNsdRskVucOhI8p9PQtUKIRfdChcUDij8GyCBDcURhRmFLIC4aWuArQo1ChMKPzcizuMKJSmwR9TyNb0nB1/WM1/hA83Ehb17q7z5AAAAABJRU5ErkJggg==)
            }

            .m-comment .m-comment-content {
                margin-bottom: .16rem;
                padding-right: .3rem
            }

            .m-comment .m-comment-content .u-inner {
                white-space: pre-line;
                word-wrap: break-word;
                word-break: break-all;
                font-size: .28rem;
                line-height: .42rem;
                color: #333;
                font-weight: 400
            }

            .m-comment .m-comment-time .u-time {
                color: #7f7f7f;
                padding-right: .4rem;
                font-size: .24rem
            }

            .m-comment .m-comment-ft {
                -webkit-flex-flow: row nowrap;
                -webkit-box-orient: horizontal;
                -webkit-box-direction: normal;
                -ms-flex-flow: row nowrap;
                flex-flow: row nowrap;
                -webkit-box-align: center;
                -webkit-align-items: center;
                -ms-flex-align: center;
                align-items: center;
                -webkit-box-pack: center;
                -webkit-justify-content: center;
                -ms-flex-pack: center;
                justify-content: center
            }

            .m-comment .m-comment-ft,.m-comment .m-comment-ft .CustomerService-wrap {
                display: -webkit-box;
                display: -webkit-flex;
                display: -ms-flexbox;
                display: flex
            }

            .m-comment .m-comment-ft .CustomerService-wrap {
                margin-right: .3rem;
                margin-top: .22rem;
                padding: .2rem;
                background-color: rgba(0,0,0,.03);
                border-radius: .02rem;
                width: 100%
            }

            .m-comment .m-comment-ft .CustomerService-wrap .CustomerService-content {
                font-size: .28rem;
                line-height: .38rem;
                color: #7f7f7f;
                word-break: break-all
            }

            .m-comment .m-comment-ft .CustomerService-wrap .CustomerService-content .CustomerService-title {
                color: #333
            }

            .m-topicComments-ft {
                text-align: center;
                position: relative;
                font-size: .28rem;
                line-height: 1.04rem
            }

            .m-topicComments-ft:after {
                content: "";
                display: block;
                position: absolute;
                left: 0;
                top: 0;
                width: 100%;
                height: 1px;
                background-color: #d9d9d9;
                -webkit-transform: scaleY(.5);
                -ms-transform: scaleY(.5);
                transform: scaleY(.5)
            }

            .m-topicComments-ft .u-footer {
                display: block;
                color: #333;
                -webkit-tap-highlight-color: transparent
            }

			 @media screen and (max-width: 440px) {
                .m-goods-item {
					width: 50%;
				}
				.m-goods-item:nth-child(2n) {
					padding: .2rem .2rem .13rem .1rem
				}
            }
            @media screen and (min-width:321px) and (max-width:375px){
			    .m-topicComments{
					padding-bottom: 100px;
				}
			}
			@media screen and (min-width:376px) and (max-width:440px){
			    .m-topicComments{
					padding-bottom: 150px;
				}
			}

            
            
		</style>

	</head>

	<body>
		<div class="g-doc">
			<div class="g-wrap m-wrap2">
				<p class="u-topic-tlt J-title">除甲醛，这些小妙招来帮你</p>
				<div class="m-author">
					<div class="u-headpic"><img src="https://yanxuan.nosdn.127.net/256d81aa757b7c91c1fc7d87de5fb968.jpg?imageView&amp;quality=95&amp;thumbnail=120x120" class="headpic J-ava"></div>
					<p class="u-nickname J-uname">海外组：太阳</p>
				</div>
				<div class="m-topic-detail">
					<p class="u-detail J-content">甲醛这种空气污染物，在日常生活中无处不在。无论是人造木地板、家具，还是地毯、窗帘，都会在8~15年内缓慢的释放甲醛。哪怕是住了好几年的房子、开的车子也会在无形中散发甲醛。想要解决这个大难题？我这里有几个小妙招可以帮你～<br><br>第1个小妙招当然就是大家常用的空气净化器了，智造的这款空气净化器采用物理净化，用甲醛分解网和活性炭网来过滤甲醛，同时还能去除PM2.5等有害物质，让你在家也能呼吸到清新雨林般的新鲜空气。<br><br>第2个小妙招，是我从美国为你寻觅的这款除甲醛神器——真正分解有毒分子的除甲醛海绵。在美国，它被广泛应用于工厂、医院、学校各大机构，是得到过官方认证的实力派。和单一竹炭吸附相比，除甲醛海绵先通过活性炭吸附，再用天然凝胶去分解，把甲醛转化成水和二氧化碳。不用担心吸收满了之后再被释放出来，有效避免二次污染。而且所用原料全部都是天然植物的，安全环保。在家里、车里随时常备着，自己和家人的呼吸环境就有了保障。<br><br>之后还会上线更多新颖的包装，换上插画风或是简约风的壳子，让它无论放在哪一处，都是嗅觉和视觉的双重满足。</p>
					<div class="m-swipe-wrap" style="display:none"></div>
				</div>
			</div>
			<div class="g-wrap m-wrap5" style="display: block;">
				<div class="m-goods-gather">
					<ul class="m-goods-list">
						<li class="m-goods-item">
							<a href="http://you.163.com/item/detail?id=1621025&amp;_stat_subject=7989" class="m-goods-con PSC_J_normal_statistics_Goods">
								<div class="u-pic"> <img src="https://yanxuan.nosdn.127.net/2d43d642d928240ef2013e8da1c133b2.png?imageView&amp;quality=90&amp;thumbnail=320x320" class="pic"> </div>
								<div class="u-desc">有效吸收甲醛、去除空间异味</div>
								<div class="u-detail">
									<p class="name f-tof">美国制造 除甲醛空气净化剂227g</p>
									<p class="price-box"><span class="price">45</span></p>
								</div>
								<p class="u-specification">美国制造</p>
							</a>
						</li>
						<li class="m-goods-item">
							<a href="http://you.163.com/item/detail?id=1156045&amp;_stat_subject=7989" class="m-goods-con PSC_J_normal_statistics_Goods">
								<div class="u-pic"> <img src="https://yanxuan.nosdn.127.net/534aa5bfc31d690c0cebf31f9710e5af.png?imageView&amp;quality=90&amp;thumbnail=320x320" class="pic"> </div>
								<div class="u-desc">除尘、除甲醛、PM2.5指数实时显示</div>
								<div class="m-status-box">
									<p class="u-status gradientPrice">满折</p>
								</div>
								<div class="u-detail">
									<p class="name f-tof">空气净化器</p>
									<p class="price-box"><span class="price">999</span></p>
								</div>
							</a>
						</li>
						<li class="m-goods-item">
							<a href="http://you.163.com/item/detail?id=1401004&amp;_stat_subject=7989" class="m-goods-con PSC_J_normal_statistics_Goods">
								<div class="u-pic"> <img src="https://yanxuan.nosdn.127.net/6c089b604b114b4e330da4766722bade.png?imageView&amp;quality=90&amp;thumbnail=320x320" class="pic"> </div>
								<div class="u-desc">360°立体风洞循环，400m³/h高能效净化！</div>
								<div class="u-detail">
									<p class="name f-tof">网易智造全方位空气净化器</p>
									<p class="price-box"><span class="price">1999</span></p>
								</div>
							</a>
						</li>
						<li class="m-goods-item">
							<a href="http://you.163.com/item/detail?id=1446059&amp;_stat_subject=7989" class="m-goods-con PSC_J_normal_statistics_Goods">
								<div class="u-pic"> <img src="https://yanxuan.nosdn.127.net/ba98e45aa559a7d75a6e392ada7736a3.png?imageView&amp;quality=90&amp;thumbnail=320x320" class="pic"> </div>
								<div class="u-desc">如置身于阿尔卑斯雪山 呼吸纯净空气</div>
								<div class="m-status-box">
									<p class="u-status gradientPrice">超级闪购</p>
								</div>
								<div class="u-detail">
									<p class="name f-tof">空气净化器Pro</p>
									<p class="price-box"><span class="price">1099</span><span class="tip">¥1299</span></p>
								</div>
							</a>
						</li>
						<li class="m-goods-item">
							<a href="http://you.163.com/item/detail?id=1619024&amp;_stat_subject=7989" class="m-goods-con PSC_J_normal_statistics_Goods">
								<div class="u-pic"> <img src="https://yanxuan.nosdn.127.net/8113b50e29d3c5c8cc1a6c186998edaa.png?imageView&amp;quality=90&amp;thumbnail=320x320" class="pic"> </div>
								<div class="u-desc">10+air新风，呼吸间，清新已达深处</div>
								<div class="u-detail">
									<p class="name f-tof">10+air 壁挂新风机</p>
									<p class="price-box"><span class="price">2498</span></p>
								</div>
							</a>
						</li>
						<li class="m-goods-item">
							<a href="http://you.163.com/item/detail?id=1263004&amp;_stat_subject=7989" class="m-goods-con PSC_J_normal_statistics_Goods">
								<div class="u-pic"> <img src="https://yanxuan.nosdn.127.net/225ad2ccbeb23bc54925402c17d298f2.png?imageView&amp;quality=90&amp;thumbnail=320x320" class="pic"> </div>
								<div class="u-desc">CADR值高达70m³/h</div>
								<div class="m-status-box">
									<p class="u-status gradientPrice">满折</p>
								</div>
								<div class="u-detail">
									<p class="name f-tof">车载空气净化器</p>
									<p class="price-box"><span class="price">399</span></p>
								</div>
							</a>
						</li>
					</ul>
				</div>
			</div>

			<div id="j-topicComments" class="J_topicComments">
				<div class="m-topicComments">
					<div class="m-topicComments-container">
						<div class="m-topicComments-hd">
							<div class="u-inner">
								<div class="text">精选留言</div>
								<a href="javascript:;" class="btn-add-comment J_add_comment"></a>
							</div>
						</div>
						<div class="m-topicComments-bd">
							<div class="m-commentlist">
								<div class="m-comment">
									<div class="m-comment-hd">
										<div class="u-left"> <img class="avatar" src="http://yanxuan.nosdn.127.net/a1b3345933d3b308f64b675246369566?imageView&amp;quality=90&amp;thumbnail=64x64"> <span class="name">L****U</span> <span class="icon icon-v2"></span> </div>
										<div>
											<div class="u-right thumbsUpWrap"> <span class="thumbsUpNum">37</span>
												<a href="javascript:;" class="icon-thumbsUp J_thumbsUp" data-topiccommentid="101490285"></a>
											</div>
										</div>
									</div>
									<div class="m-comment-content">
										<div class="u-inner">甲醛无色无味吖！小伙伴们，但是甲醛溶于水 新买的窗帘 床品 衣物一定要先过水再使用哦！尤其是家里有宝宝的</div>
									</div>
									<div class="m-comment-time"> <span class="u-time">2018-09-10 18:11:25</span> </div>
								</div>
								<div class="m-comment">
									<div class="m-comment-hd">
										<div class="u-left"> <img class="avatar" src="https://yanxuan.nosdn.127.net/9d77a48ef5850989a4462c74ed1e7046.jpg?imageView&amp;quality=90&amp;thumbnail=64x64"> <span class="name">阿****木</span> <span class="icon icon-v2"></span> </div>
										<div>
											<div class="u-right thumbsUpWrap"> <span class="thumbsUpNum">21</span>
												<a href="javascript:;" class="icon-thumbsUp J_thumbsUp" data-topiccommentid="101490255"></a>
											</div>
										</div>
									</div>
									<div class="m-comment-content">
										<div class="u-inner">我也买了，放到房间去味还是比较明显的，本来一股装修的味道，放两三天都是这个的香味了</div>
									</div>
									<div class="m-comment-time"> <span class="u-time">2018-09-07 12:30:08</span> </div>
								</div>
								<div class="m-comment">
									<div class="m-comment-hd">
										<div class="u-left"> <img class="avatar" src="http://yanxuan.nosdn.127.net/e0b8b50313f54e17d5ce19e41464abdf.png?imageView&amp;quality=90&amp;thumbnail=64x64"> <span class="name">阿****</span> <span class="icon icon-v6"></span> </div>
										<div>
											<div class="u-right thumbsUpWrap"> <span class="thumbsUpNum">15</span>
												<a href="javascript:;" class="icon-thumbsUp J_thumbsUp" data-topiccommentid="101490306"></a>
											</div>
										</div>
									</div>
									<div class="m-comment-content">
										<div class="u-inner">最近搬办公室，买了十来盒囤着，和绿萝一起配合，希望有用！</div>
									</div>
									<div class="m-comment-time"> <span class="u-time">2018-09-12 10:55:53</span> </div>
								</div>
								<div class="m-comment">
									<div class="m-comment-hd">
										<div class="u-left"> <img class="avatar" src="//yanxuan.nosdn.127.net/8945ae63d940cc42406c3f67019c5cb6.png?imageView&amp;quality=90&amp;thumbnail=64x64"> <span class="name">d****2</span> <span class="icon icon-v5"></span> </div>
										<div>
											<div class="u-right thumbsUpWrap"> <span class="thumbsUpNum">14</span>
												<a href="javascript:;" class="icon-thumbsUp J_thumbsUp" data-topiccommentid="101490305"></a>
											</div>
										</div>
									</div>
									<div class="m-comment-content">
										<div class="u-inner">装修好两年多了，到夏天还是感觉有味道，买了这个安心点，健康最重要</div>
									</div>
									<div class="m-comment-time"> <span class="u-time">2018-09-12 10:52:34</span> </div>
								</div>
								<div class="m-comment">
									<div class="m-comment-hd">
										<div class="u-left"> <img class="avatar" src="https://yanxuan.nosdn.127.net/29446b05393a649560236bef34a3e5f2?imageView&amp;quality=90&amp;thumbnail=64x64"> <span class="name">A****澜</span> <span class="icon icon-v6"></span> </div>
										<div>
											<div class="u-right thumbsUpWrap"> <span class="thumbsUpNum">10</span>
												<a href="javascript:;" class="icon-thumbsUp J_thumbsUp" data-topiccommentid="101490308"></a>
											</div>
										</div>
									</div>
									<div class="m-comment-content">
										<div class="u-inner">在家里放的都是竹炭吸附，但总是担心吸附满了甲醛不知道啥时候就又释放出来……之前就用过美国airsponge，但是都要海淘而且价格不菲，严选这么强大竟然找到人家供应商了！为严选打个call! 趁机多囤几个</div>
									</div>
									<div class="m-comment-time"> <span class="u-time">2018-09-12 11:09:57</span> </div>
								</div>
							</div>
						</div>
						<div class="m-topicComments-ft">
							<a href="javascript:;" class="u-footer J_comment_list">查看更多</a>
						</div>
					</div>
				</div>
			</div>

		</div>

	</body>

</html>