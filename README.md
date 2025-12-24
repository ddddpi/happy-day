# happy-day
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <!-- 适配微信手机屏幕 -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>苹果图案</title>
    <style>
        /* 页面整体样式：居中+深色背景 */
        body {
            margin: 0;
            padding: 0;
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            background-color: #f5f5f5;
        }

        /* 苹果主体：红色渐变+圆形轮廓+苹果形状 */
        .apple {
            width: 200px;
            height: 220px;
            background: linear-gradient(135deg, #e74c3c 0%, #c0392b 100%);
            border-radius: 50% 50% 50% 50% / 60% 60% 40% 40%;
            position: relative;
            /* 轻微摆动动画，更生动 */
            animation: swing 3s ease-in-out infinite;
        }

        /* 苹果凹陷处 */
        .apple::before {
            content: '';
            position: absolute;
            top: -10px;
            left: 70px;
            width: 60px;
            height: 40px;
            background-color: #f5f5f5;
            border-radius: 50%;
            transform: rotate(-15deg);
        }

        /* 苹果果柄 */
        .apple-stem {
            position: absolute;
            top: -20px;
            left: 90px;
            width: 20px;
            height: 30px;
            background: linear-gradient(90deg, #8d6e63 0%, #6d4c41 100%);
            border-radius: 50% 50% 0 0;
            transform: rotate(-30deg);
        }

        /* 苹果叶子 */
        .apple-leaf {
            position: absolute;
            top: -25px;
            left: 100px;
            width: 30px;
            height: 25px;
            background: linear-gradient(135deg, #2ecc71 0%, #27ae60 100%);
            border-radius: 0 50% 50% 0;
            transform: rotate(20deg);
        }

        /* 摆动动画 */
        @keyframes swing {
            0%, 100% { transform: rotate(-3deg); }
            50% { transform: rotate(3deg); }
        }

        /* 适配小屏幕（手机） */
        @media (max-width: 375px) {
            .apple {
                width: 160px;
                height: 180px;
            }
            .apple-stem {
                top: -15px;
                left: 70px;
                width: 16px;
                height: 25px;
            }
            .apple-leaf {
                top: -20px;
                left: 80px;
                width: 25px;
                height: 20px;
            }
        }
    </style>
</head>
<body>
    <!-- 苹果容器 -->
    <div class="apple">
        <div class="apple-stem"></div>
        <div class="apple-leaf"></div>
    </div>
</body>
</html>
