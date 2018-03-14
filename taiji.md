<!DOCTYPE html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<title>太极图</title>
	<style>
		.taiji {
			position: relative;
			width: 0;
			height: 400px;
			border-left: 200px solid #000;
			border-right: 200px solid #fff;
			box-shadow: 2px 2px 2px #666;
			border-radius: 200px;
			animation: rot 5s infinite linear;
			}
			.taiji::after{
				content: "";
				position: absolute;
				width: 40px;
				height: 40px;
				border: 80px  solid #fff;
				border-radius: 100px;
				left: -100px;
				bottom: 0;
				background: #000;
			}
			.taiji::before{
				content: "";
				position: absolute;
				width: 40px;
				height: 40px;
				border: 80px solid #000;
				border-radius: 100px;
				z-index: 10;
				top: 0;
				left: -100px;
				background: #fff;
			}
	@keyframes rot {
		0% {
			transform: rotate(0deg);
		}
		50%{
			transform: rotate(180deg);
		}
		100%{
			transform: rotate(360deg);
		}
	}

	</style>
</head>
<body>
	<div class="taiji"></div>
</body>
</html>