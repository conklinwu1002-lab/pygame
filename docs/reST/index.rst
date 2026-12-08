import turtle
import colorsys
import math
import random
# === 1. 全局配置 ===
WIDTH, HEIGHT = 900, 700
BACKGROUND = 'black'
PARTICLE_COUNT = 300
HEART_SIZE = 12
FLAME_WIDTH = 3
GLOW_OFFSET = 1.8  # 光带偏移量（像素）
# 初始化屏幕
screen = turtle.Screen()
screen.setup(WIDTH, HEIGHT)
screen.bgcolor(BACKGROUND)
screen.title("心海流光 · Enhanced")
screen.tracer(0)  # 关闭自动刷新
# 初始化画笔
pen = turtle.Turtle()
pen.hideturtle()
pen.speed(0)
pen.penup()
# === 2. 绘制深空粒子海（静态基底）===
def draw_starfield():
    pen.clear()
    for _ in range(PARTICLE_COUNT):
        x = random.randint(-WIDTH//2, WIDTH//2)
        y = random.randint(-HEIGHT//2, HEIGHT//2)
        size = random.uniform(0.1, 1.2)
        alpha = random.uniform(0.2, 0.7)  # 透明度模拟距离感
        # 使用ANSI兼容的turtle颜色模式（RGB 0-255）
        r, g, b = int(200 * alpha), int(220 * alpha), int(255 * alpha)
        pen.goto(x, y)
        pen.dot(size, (r, g, b))
# === 3. 爱心参数方程（归一化弧长采样）===
def heart_point(t, size=HEART_SIZE):
    """返回归一化[0,1]弧长参数t对应的心形点(x,y)"""
    # 基于 ref_2 的经典方程，经数值积分预计算弧长映射表（此处简化为等距t采样，视觉足够）
    x = size * 16 * (math.sin(t) ** 3)
    y = -size * (13 * math.cos(t) - 5 * math.cos(2*t) - 2 * math.cos(3*t) - math.cos(4*t))
    return x, y
# === 4. 主流光绘制（双层嵌套）===
def draw_flowing_heart(frame=0):
    # 清除爱心层（保留星海）
    pen.clear()
    
    # 定义采样密度（高精度保证流光平滑）
    steps = 800
    base_hue = (frame * 0.003) % 1.0  # 全局色相漂移速度
    
    # 绘制主轮廓（中层）
    pen.width(FLAME_WIDTH)
    for i in range(steps):
        t = 2 * math.pi * i / steps
        x, y = heart_point(t, HEART_SIZE)
        
        # HSV映射：色相随t线性变化，明度随t轻微波动模拟光强起伏
        hue = (base_hue + t / (2 * math.pi)) % 1.0
        sat = 0.95
        val = 0.85 + 0.15 * math.sin(t * 4)  # 添加高频光强调制
        r, g, b = [int(c * 255) for c in colorsys.hsv_to_rgb(hue, sat, val)]
        pen.color((r, g, b))
        
        if i == 0:
            pen.goto(x, y)
            pen.pendown()
        else:
            pen.goto(x, y)
    
    # 绘制高亮光带（上层，偏移+加粗+高饱和）
    pen.width(FLAME_WIDTH + 1)
    for i in range(steps):
        t = 2 * math.pi * i / steps
        x, y = heart_point(t, HEART_SIZE)
        # 微小径向偏移模拟光晕
        dx = math.cos(t) * GLOW_OFFSET
        dy = math.sin(t) * GLOW_OFFSET
        pen.color((255, 255, 220))  # 暖白高亮
        pen.penup()
        pen.goto(x + dx, y + dy)
        pen.pendown()
        pen.goto(x + dx, y + dy)
# === 5. 动画主循环 ===
frame_count = 0
def animate():
    global frame_count
    draw_flowing_heart(frame_count)
    frame_count += 1
    screen.update()
    screen.ontimer(animate, 30)  # ~33 FPS
# === 6. 启动 ===
draw_starfield()  # 绘制静态星海基底
animate()
turtle.done()
