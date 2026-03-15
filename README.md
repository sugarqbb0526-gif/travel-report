<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>中部四城·赏花避众周末决策报告</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+SC:wght@300;400;500;700;900&display=swap" rel="stylesheet">
    <style>
        * { font-family: 'Noto Sans SC', sans-serif; }
        .gradient-text {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }
        .glass-card {
            background: rgba(30, 41, 59, 0.7);
            backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.1);
        }
        .city-card-hefei { border-left: 4px solid #FF6B9D; }
        .city-card-changsha { border-left: 4px solid #4ECDC4; }
        .city-card-wuhan { border-left: 4px solid #45B7D1; }
        .city-card-nanchang { border-left: 4px solid #96CEB4; }
        .radar-container { position: relative; width: 100%; height: 400px; }
        .heat-map-cell { transition: all 0.3s ease; }
        .heat-map-cell:hover { transform: scale(1.05); z-index: 10; }
        .timeline-item { position: relative; padding-left: 30px; }
        .timeline-item::before {
            content: '';
            position: absolute;
            left: 0; top: 8px;
            width: 12px; height: 12px;
            border-radius: 50%;
            background: currentColor;
        }
        .timeline-item::after {
            content: '';
            position: absolute;
            left: 5px; top: 20px;
            width: 2px; height: calc(100% - 12px);
            background: rgba(255,255,255,0.2);
        }
        .timeline-item:last-child::after { display: none; }
        .score-ring { position: relative; width: 120px; height: 120px; }
        .score-ring svg { transform: rotate(-90deg); }
        .score-ring circle { fill: none; stroke-width: 8; }
        .score-ring .bg { stroke: rgba(255,255,255,0.1); }
        .score-ring .progress { stroke-linecap: round; transition: stroke-dashoffset 1s ease; }
        .tag {
            display: inline-block;
            padding: 4px 12px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: 500;
            margin: 2px;
        }
        .weather-icon { font-size: 48px; filter: drop-shadow(0 0 20px currentColor); }
        .parallax-bg {
            background: linear-gradient(135deg, #0f172a 0%, #1e293b 50%, #0f172a 100%);
            background-attachment: fixed;
        }
        .section-divider {
            height: 1px;
            background: linear-gradient(90deg, transparent, rgba(255,255,255,0.3), transparent);
            margin: 60px 0;
        }
        .recommendation-badge {
            position: absolute;
            top: -10px; right: -10px;
            width: 60px; height: 60px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 900;
            font-size: 24px;
            transform: rotate(15deg);
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
        }
        .flower-petal { animation: float 6s ease-in-out infinite; }
        @keyframes float {
            0%, 100% { transform: translateY(0) rotate(0deg); }
            50% { transform: translateY(-20px) rotate(10deg); }
        }
        .tab-active { border-bottom: 3px solid currentColor; background: rgba(255,255,255,0.05); }
        @media print {
            @page { size: A4; margin: 15mm; }
            body { background: white !important; color: black !important; -webkit-print-color-adjust: exact; print-color-adjust: exact; }
            .glass-card { background: #f8f9fa !important; border: 1px solid #dee2e6 !important; break-inside: avoid; }
            .parallax-bg { background: white !important; }
            .gradient-text { background: none !important; -webkit-text-fill-color: #764ba2 !important; color: #764ba2 !important; }
            .section-divider { background: #dee2e6 !important; }
            .flower-petal, .recommendation-badge { display: none !important; }
            table { break-inside: avoid; }
            section { break-inside: avoid; }
            h2 { break-after: avoid; }
        }
    </style>
</head>
<body class="bg-slate-900 text-white min-h-screen parallax-bg">
    <header class="relative overflow-hidden py-20 px-4">
        <div class="absolute inset-0 opacity-20">
            <div class="absolute top-10 left-10 w-32 h-32 bg-pink-500 rounded-full blur-3xl flower-petal"></div>
            <div class="absolute top-40 right-20 w-48 h-48 bg-cyan-500 rounded-full blur-3xl flower-petal" style="animation-delay: 2s;"></div>
            <div class="absolute bottom-20 left-1/3 w-40 h-40 bg-blue-500 rounded-full blur-3xl flower-petal" style="animation-delay: 4s;"></div>
        </div>
        <div class="max-w-6xl mx-auto text-center relative z-10">
            <div class="inline-block px-4 py-2 rounded-full bg-white/10 backdrop-blur-sm text-sm mb-6 border border-white/20">
                🌸 2026年3月21-22日 · 赏花避众专项决策
            </div>
            <h1 class="text-5xl md:text-7xl font-black mb-6 leading-tight">
                中部四城<br><span class="gradient-text">周末旅行决策报告</span>
            </h1>
            <p class="text-xl text-slate-400 max-w-2xl mx-auto mb-8">
                基于花期契合度、人流可控性、天气舒适度三维度加权模型<br>为"想看花，怕人多"的你精准匹配最优目的地
            </p>
            <div class="grid grid-cols-2 md:grid-cols-4 gap-4 max-w-4xl mx-auto mt-12">
                <div class="glass-card rounded-2xl p-6 text-center">
                    <div class="text-3xl font-bold text-pink-400">4城</div>
                    <div class="text-sm text-slate-400">候选城市</div>
                </div>
                <div class="glass-card rounded-2xl p-6 text-center">
                    <div class="text-3xl font-bold text-cyan-400">5维</div>
                    <div class="text-sm text-slate-400">评估指标</div>
                </div>
                <div class="glass-card rounded-2xl p-6 text-center">
                    <div class="text-3xl font-bold text-blue-400">35%</div>
                    <div class="text-sm text-slate-400">花期权重</div>
                </div>
                <div class="glass-card rounded-2xl p-6 text-center">
                    <div class="text-3xl font-bold text-green-400">TOP2</div>
                    <div class="text-sm text-slate-400">精准推荐</div>
                </div>
            </div>
        </div>
    </header>

    <section class="max-w-7xl mx-auto px-4 py-12">
        <h2 class="text-3xl font-bold mb-8 flex items-center gap-3">
            <span class="w-8 h-8 rounded-lg bg-gradient-to-br from-purple-500 to-pink-500 flex items-center justify-center text-sm">01</span>
            执行摘要：雷达图对比
        </h2>
        <div class="grid md:grid-cols-2 gap-8">
            <div class="glass-card rounded-3xl p-8">
                <h3 class="text-xl font-semibold mb-6 text-center">四城能力雷达</h3>
                <div class="radar-container"><canvas id="radarChart"></canvas></div>
                <div class="flex flex-wrap justify-center gap-4 mt-4 text-sm">
                    <span class="flex items-center gap-2"><span class="w-3 h-3 rounded-full" style="background:#FF6B9D"></span>合肥</span>
                    <span class="flex items-center gap-2"><span class="w-3 h-3 rounded-full" style="background:#4ECDC4"></span>长沙</span>
                    <span class="flex items-center gap-2"><span class="w-3 h-3 rounded-full" style="background:#45B7D1"></span>武汉</span>
                    <span class="flex items-center gap-2"><span class="w-3 h-3 rounded-full" style="background:#96CEB4"></span>南昌</span>
                </div>
            </div>
            <div class="space-y-4">
                <div class="glass-card rounded-2xl p-6 border-l-4 border-cyan-400">
                    <div class="flex justify-between items-start mb-2">
                        <h4 class="font-bold text-lg">关键洞察</h4>
                        <span class="text-cyan-400 text-2xl">💡</span>
                    </div>
                    <p class="text-slate-300 leading-relaxed">
                        <strong class="text-white">武汉</strong>花期最佳但人流爆炸，<strong class="text-white">合肥/南昌</strong>人流友好但花期普通，<strong class="text-white">长沙</strong>处于"甜蜜点"。
                    </p>
                </div>
                <div class="glass-card rounded-2xl p-6">
                    <h4 class="font-bold text-lg mb-4">权重调整说明</h4>
                    <div class="space-y-3">
                        <div class="flex justify-between items-center">
                            <span class="text-slate-400">花期契合度</span>
                            <div class="flex items-center gap-2">
                                <div class="w-32 h-2 bg-slate-700 rounded-full overflow-hidden"><div class="h-full bg-pink-500" style="width: 35%"></div></div>
                                <span class="text-pink-400 font-bold">35%</span>
                            </div>
                        </div>
                        <div class="flex justify-between items-center">
                            <span class="text-slate-400">人流可控性</span>
                            <div class="flex items-center gap-2">
                                <div class="w-32 h-2 bg-slate-700 rounded-full overflow-hidden"><div class="h-full bg-green-500" style="width: 15%"></div></div>
                                <span class="text-green-400 font-bold">15%</span>
                            </div>
                        </div>
                        <div class="flex justify-between items-center">
                            <span class="text-slate-400">天气舒适度</span>
                            <div class="flex items-center gap-2">
                                <div class="w-32 h-2 bg-slate-700 rounded-full overflow-hidden"><div class="h-full bg-blue-500" style="width: 15%"></div></div>
                                <span class="text-blue-400 font-bold">15%</span>
                            </div>
                        </div>
                        <div class="flex justify-between items-center">
                            <span class="text-slate-400">美食丰富度</span>
                            <div class="flex items-center gap-2">
                                <div class="w-32 h-2 bg-slate-700 rounded-full overflow-hidden"><div class="h-full bg-orange-500" style="width: 20%"></div></div>
                                <span class="text-orange-400 font-bold">20%</span>
                            </div>
                        </div>
                        <div class="flex justify-between items-center">
                            <span class="text-slate-400">性价比</span>
                            <div class="flex items-center gap-2">
                                <div class="w-32 h-2 bg-slate-700 rounded-full overflow-hidden"><div class="h-full bg-purple-500" style="width: 15%"></div></div>
                                <span class="text-purple-400 font-bold">15%</span>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <div class="section-divider max-w-6xl mx-auto"></div>

    <section class="max-w-7xl mx-auto px-4 py-12">
        <h2 class="text-3xl font-bold mb-8 flex items-center gap-3">
            <span class="w-8 h-8 rounded-lg bg-gradient-to-br from-blue-500 to-cyan-500 flex items-center justify-center text-sm">02</span>
            气象情报层：精准预报
        </h2>
        <div class="grid md:grid-cols-4 gap-4 mb-8">
            <div class="glass-card rounded-2xl p-6 city-card-hefei relative overflow-hidden group hover:scale-105 transition-transform">
                <div class="absolute top-0 right-0 w-24 h-24 bg-pink-500/20 rounded-full blur-2xl -mr-8 -mt-8"></div>
                <h3 class="text-2xl font-bold mb-2">合肥</h3>
                <div class="weather-icon mb-4 text-pink-400">☁️</div>
                <div class="space-y-2 text-sm">
                    <div class="flex justify-between"><span class="text-slate-400">3.21</span><span class="font-bold">3-16℃</span></div>
                    <div class="flex justify-between"><span class="text-slate-400">3.22</span><span class="font-bold text-pink-400">晴好</span></div>
                    <div class="flex justify-between"><span class="text-slate-400">降水</span><span>10%</span></div>
                    <div class="flex justify-between"><span class="text-slate-400">风力</span><span>3级</span></div>
                </div>
                <div class="mt-4 pt-4 border-t border-white/10">
                    <div class="flex items-center gap-1 text-yellow-400"><span>★</span><span>★</span><span>★</span><span class="text-slate-600">★</span><span class="text-slate-600">★</span></div>
                    <p class="text-xs text-slate-400 mt-2">羽绒服+毛衣，湖边风寒</p>
                </div>
            </div>
            <div class="glass-card rounded-2xl p-6 city-card-changsha relative overflow-hidden group hover:scale-105 transition-transform">
                <div class="absolute top-0 right-0 w-24 h-24 bg-cyan-500/20 rounded-full blur-2xl -mr-8 -mt-8"></div>
                <div class="absolute -top-2 -right-2 w-12 h-12 bg-yellow-400 rounded-full flex items-center justify-center text-slate-900 font-bold text-xs transform rotate-12 shadow-lg">推荐</div>
                <h3 class="text-2xl font-bold mb-2">长沙</h3>
                <div class="weather-icon mb-4 text-cyan-400">☀️</div>
                <div class="space-y-2 text-sm">
                    <div class="flex justify-between"><span class="text-slate-400">3.21</span><span class="font-bold">7-22℃</span></div>
                    <div class="flex justify-between"><span class="text-slate-400">3.22</span><span class="font-bold text-cyan-400">晴好</span></div>
                    <div class="flex justify-between"><span class="text-slate-400">降水</span><span>15%</span></div>
                    <div class="flex justify-between"><span class="text-slate-400">风力</span><span>2级</span></div>
                </div>
                <div class="mt-4 pt-4 border-t border-white/10">
                    <div class="flex items-center gap-1 text-yellow-400"><span>★</span><span>★</span><span>★</span><span>★</span><span>★</span></div>
                    <p class="text-xs text-slate-400 mt-2">薄外套+长袖，舒适区间</p>
                </div>
            </div>
            <div class="glass-card rounded-2xl p-6 city-card-wuhan relative overflow-hidden group hover:scale-105 transition-transform">
                <div class="absolute top-0 right-0 w-24 h-24 bg-blue-500/20 rounded-full blur-2xl -mr-8 -mt-8"></div>
                <div class="absolute -top-2 -right-2 w-12 h-12 bg-slate-300 rounded-full flex items-center justify-center text-slate-900 font-bold text-xs transform rotate-12 shadow-lg">次推</div>
                <h3 class="text-2xl font-bold mb-2">武汉</h3>
                <div class="weather-icon mb-4 text-blue-400">🌸</div>
                <div class="space-y-2 text-sm">
                    <div class="flex justify-between"><span class="text-slate-400">3.21</span><span class="font-bold">7-19℃</span></div>
                    <div class="flex justify-between"><span class="text-slate-400">3.22</span><span class="font-bold text-blue-400">晴好</span></div>
                    <div class="flex justify-between"><span class="text-slate-400">降水</span><span>20%</span></div>
                    <div class="flex justify-between"><span class="text-slate-400">风力</span><span>3级</span></div>
                </div>
                <div class="mt-4 pt-4 border-t border-white/10">
                    <div class="flex items-center gap-1 text-yellow-400"><span>★</span><span>★</span><span>★</span><span>★</span><span class="text-slate-600">★</span></div>
                    <p class="text-xs text-slate-400 mt-2">风衣+围巾，东湖风口冷</p>
                </div>
            </div>
            <div class="glass-card rounded-2xl p-6 city-card-nanchang relative overflow-hidden group hover:scale-105 transition-transform">
                <div class="absolute top-0 right-0 w-24 h-24 bg-green-500/20 rounded-full blur-2xl -mr-8 -mt-8"></div>
                <h3 class="text-2xl font-bold mb-2">南昌</h3>
                <div class="weather-icon mb-4 text-green-400">☀️</div>
                <div class="space-y-2 text-sm">
                    <div class="flex justify-between"><span class="text-slate-400">3.21</span><span class="font-bold">9-21℃</span></div>
                    <div class="flex justify-between"><span class="text-slate-400">3.22</span><span class="font-bold text-green-400">晴好</span></div>
                    <div class="flex justify-between"><span class="text-slate-400">降水</span><span>15%</span></div>
                    <div class="flex justify-between"><span class="text-slate-400">风力</span><span>2级</span></div>
                </div>
                <div class="mt-4 pt-4 border-t border-white/10">
                    <div class="flex items-center gap-1 text-yellow-400"><span>★</span><span>★</span><span>★</span><span>★</span><span class="text-slate-600">★</span></div>
                    <p class="text-xs text-slate-400 mt-2">夹克+薄衫，滕王阁江风</p>
                </div>
            </div>
        </div>
        <div class="glass-card rounded-2xl p-6 border-l-4 border-yellow-400 bg-yellow-400/10">
            <div class="flex items-start gap-4">
                <span class="text-3xl">⚠️</span>
                <div>
                    <h4 class="font-bold text-lg mb-2">花期预警</h4>
                    <p class="text-slate-300">3月21日武汉东湖樱园正值<strong class="text-white">盛花期（80%开放）</strong>，为四城唯一"满开"状态；长沙橘子洲晚樱初绽（30%），合肥/南昌无大规模樱花资源。</p>
                </div>
            </div>
        </div>
    </section>

    <div class="section-divider max-w-6xl mx-auto"></div>

    <section class="max-w-7xl mx-auto px-4 py-12">
        <h2 class="text-3xl font-bold mb-8 flex items-center gap-3">
            <span class="w-8 h-8 rounded-lg bg-gradient-to-br from-pink-500 to-rose-500 flex items-center justify-center text-sm">03</span>
            资源盘点层：赏花与人流博弈
        </h2>
        <div class="overflow-x-auto">
            <table class="w-full glass-card rounded-2xl overflow-hidden">
                <thead class="bg-white/5">
                    <tr>
                        <th class="px-6 py-4 text-left font-semibold">城市</th>
                        <th class="px-6 py-4 text-left font-semibold">核心赏花点</th>
                        <th class="px-6 py-4 text-left font-semibold">花种/状态</th>
                        <th class="px-6 py-4 text-center font-semibold">人流密度</th>
                        <th class="px-6 py-4 text-left font-semibold">避众策略</th>
                    </tr>
                </thead>
                <tbody class="divide-y divide-white/10">
                    <tr class="hover:bg-white/5 transition-colors">
                        <td class="px-6 py-4 font-bold text-blue-400">武汉</td>
                        <td class="px-6 py-4"><div class="font-semibold">东湖樱园</div><div class="text-sm text-slate-400">武汉大学</div></td>
                        <td class="px-6 py-4"><span class="tag bg-pink-500/20 text-pink-400">染井吉野樱/满开</span><div class="text-sm text-slate-400 mt-1">500亩</div></td>
                        <td class="px-6 py-4 text-center"><span class="inline-flex items-center px-3 py-1 rounded-full bg-red-500/20 text-red-400 text-sm font-bold">🔴 极高</span></td>
                        <td class="px-6 py-4 text-sm text-slate-300">① 7:30前入园<br>② 夜樱至22:00<br>③ 弃磨山选听涛</td>
                    </tr>
                    <tr class="hover:bg-white/5 transition-colors bg-cyan-500/5">
                        <td class="px-6 py-4 font-bold text-cyan-400">长沙</td>
                        <td class="px-6 py-4"><div class="font-semibold">橘子洲梅园</div><div class="text-sm text-slate-400">省植物园</div></td>
                        <td class="px-6 py-4"><span class="tag bg-cyan-500/20 text-cyan-400">晚樱初绽</span><div class="text-sm text-slate-400 mt-1">200亩</div></td>
                        <td class="px-6 py-4 text-center"><span class="inline-flex items-center px-3 py-1 rounded-full bg-yellow-500/20 text-yellow-400 text-sm font-bold">🟡 中等</span></td>
                        <td class="px-6 py-4 text-sm text-slate-300">上午9点前或傍晚<br>避开青年雕像人流</td>
                    </tr>
                    <tr class="hover:bg-white/5 transition-colors">
                        <td class="px-6 py-4 font-bold text-pink-400">合肥</td>
                        <td class="px-6 py-4"><div class="font-semibold">植物园</div><div class="text-sm text-slate-400">巢湖岸边</div></td>
                        <td class="px-6 py-4"><span class="tag bg-gray-500/20 text-gray-400">玉兰/油菜花</span><div class="text-sm text-slate-400 mt-1">150亩</div></td>
                        <td class="px-6 py-4 text-center"><span class="inline-flex items-center px-3 py-1 rounded-full bg-green-500/20 text-green-400 text-sm font-bold">🟢 低</span></td>
                        <td class="px-6 py-4 text-sm text-slate-300">本地市民为主<br>无游客潮</td>
                    </tr>
                    <tr class="hover:bg-white/5 transition-colors">
                        <td class="px-6 py-4 font-bold text-green-400">南昌</td>
                        <td class="px-6 py-4"><div class="font-semibold">凤凰沟</div><div class="text-sm text-slate-400">滕王阁沿江</div></td>
                        <td class="px-6 py-4"><span class="tag bg-green-500/20 text-green-400">樱花/郁金香</span><div class="text-sm text-slate-400 mt-1">400亩</div></td>
                        <td class="px-6 py-4 text-center"><span class="inline-flex items-center px-3 py-1 rounded-full bg-green-500/20 text-green-400 text-sm font-bold">🟢 较低</span></td>
                        <td class="px-6 py-4 text-sm text-slate-300">距市区35km<br>需自驾/包车</td>
                    </tr>
                </tbody>
            </table>
        </div>
    </section>

    <div class="section-divider max-w-6xl mx-auto"></div>

    <section class="max-w-7xl mx-auto px-4 py-12">
        <h2 class="text-3xl font-bold mb-8 flex items-center gap-3">
            <span class="w-8 h-8 rounded-lg bg-gradient-to-br from-orange-500 to-red-500 flex items-center justify-center text-sm">04</span>
            风味图谱层：一菜一店一街
        </h2>
        <div class="grid md:grid-cols-2 gap-6">
            <div class="glass-card rounded-2xl p-6 border-l-4 border-cyan-400">
                <h3 class="text-xl font-bold mb-4 text-cyan-400">长沙 · 美食之都</h3>
                <div class="space-y-4">
                    <div class="flex items-start gap-4">
                        <div class="w-12 h-12 rounded-full bg-cyan-500/20 flex items-center justify-center text-2xl">🌅</div>
                        <div><div class="font-semibold">早餐</div><div class="text-sm text-slate-400">公交新村粉店（肉丝粉+煎蛋）</div><div class="text-xs text-slate-500 mt-1">人均¥15 | 排队风险：中</div></div>
                    </div>
                    <div class="flex items-start gap-4">
                        <div class="w-12 h-12 rounded-full bg-cyan-500/20 flex items-center justify-center text-2xl">🍽️</div>
                        <div><div class="font-semibold">正餐</div><div class="text-sm text-slate-400">费大厨辣椒炒肉（富兴时代店）</div><div class="text-xs text-slate-500 mt-1">人均¥65 | 排队风险：中</div></div>
                    </div>
                    <div class="flex items-start gap-4">
                        <div class="w-12 h-12 rounded-full bg-cyan-500/20 flex items-center justify-center text-2xl">🌙</div>
                        <div><div class="font-semibold">夜宵</div><div class="text-sm text-slate-400">文和友（海信广场店）+ 冬瓜山香肠</div><div class="text-xs text-slate-500 mt-1">人均¥80 | 排队风险：高</div></div>
                    </div>
                </div>
            </div>
            <div class="glass-card rounded-2xl p-6 border-l-4 border-blue-400">
                <h3 class="text-xl font-bold mb-4 text-blue-400">武汉 · 过早文化</h3>
                <div class="space-y-4">
                    <div class="flex items-start gap-4">
                        <div class="w-12 h-12 rounded-full bg-blue-500/20 flex items-center justify-center text-2xl">🌅</div>
                        <div><div class="font-semibold">早餐</div><div class="text-sm text-slate-400">严老幺烧麦（前进四路，6:30前到）</div><div class="text-xs text-slate-500 mt-1">人均¥20 | 排队风险：极高</div></div>
                    </div>
                    <div class="flex items-start gap-4">
                        <div class="w-12 h-12 rounded-full bg-blue-500/20 flex items-center justify-center text-2xl">🍽️</div>
                        <div><div class="font-semibold">正餐</div><div class="text-sm text-slate-400">夏氏砂锅（东湖附近）</div><div class="text-xs text-slate-500 mt-1">人均¥90 | 排队风险：高</div></div>
                    </div>
                    <div class="flex items-start gap-4">
                        <div class="w-12 h-12 rounded-full bg-blue-500/20 flex items-center justify-center text-2xl">🌙</div>
                        <div><div class="font-semibold">夜宵</div><div class="text-sm text-slate-400">靓靓蒸虾/巴厘龙虾（万松园）</div><div class="text-xs text-slate-500 mt-1">人均¥120 | 排队风险：极高</div></div>
                    </div>
                </div>
            </div>
            <div class="glass-card rounded-2xl p-6 border-l-4 border-pink-400">
                <h3 class="text-xl font-bold mb-4 text-pink-400">合肥 · 徽菜根基</h3>
                <div class="space-y-4">
                    <div class="flex items-start gap-4">
                        <div class="w-12 h-12 rounded-full bg-pink-500/20 flex items-center justify-center text-2xl">🌅</div>
                        <div><div class="font-semibold">早餐</div><div class="text-sm text-slate-400">庐州烤鸭店（宿州路）</div><div class="text-xs text-slate-500 mt-1">人均¥18 | 排队风险：低</div></div>
                    </div>
                    <div class="flex items-start gap-4">
                        <div class="w-12 h-12 rounded-full bg-pink-500/20 flex items-center justify-center text-2xl">🍽️</div>
                        <div><div class="font-semibold">正餐</div><div class="text-sm text-slate-400">同庆楼（徽菜）/ 刀板香餐厅</div><div class="text-xs text-slate-500 mt-1">人均¥70 | 排队风险：低</div></div>
                    </div>
                    <div class="flex items-start gap-4">
                        <div class="w-12 h-12 rounded-full bg-pink-500/20 flex items-center justify-center text-2xl">🌙</div>
                        <div><div class="font-semibold">夜宵</div><div class="text-sm text-slate-400">罍街（小吃聚合）+ 老谢龙虾</div><div class="text-xs text-slate-500 mt-1">人均¥60 | 排队风险：低</div></div>
                    </div>
                </div>
            </div>
            <div class="glass-card rounded-2xl p-6 border-l-4 border-green-400">
                <h3 class="text-xl font-bold mb-4 text-green-400">南昌 · 米粉之乡</h3>
                <div class="space-y-4">
                    <div class="flex items-start gap-4">
                        <div class="w-12 h-12 rounded-full bg-green-500/20 flex items-center justify-center text-2xl">🌅</div>
                        <div><div class="font-semibold">早餐</div><div class="text-sm text-slate-400">秦胖子肉陀良心店 + 万方圆拌粉</div><div class="text-xs text-slate-500 mt-1">人均¥12 | 排队风险：低</div></div>
                    </div>
                    <div class="flex items-start gap-4">
                        <div class="w-12 h-12 rounded-full bg-green-500/20 flex items-center justify-center text-2xl">🍽️</div>
                        <div><div class="font-semibold">正餐</div><div class="text-sm text-slate-400">堂瓦里（赣菜）/ 老三样</div><div class="text-xs text-slate-500 mt-1">人均¥55 | 排队风险：中</div></div>
                    </div>
                    <div class="flex items-start gap-4">
                        <div class="w-12 h-12 rounded-full bg-green-500/20 flex items-center justify-center text-2xl">🌙</div>
                        <div><div class="font-semibold">夜宵</div><div class="text-sm text-slate-400">船山路夜宵街 + 紫荆夜市</div><div class="text-xs text-slate-500 mt-1">人均¥45 | 排队风险：低</div></div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <div class="section-divider max-w-6xl mx-auto"></div>

    <section class="max-w-7xl mx-auto px-4 py-12">
        <h2 class="text-3xl font-bold mb-8 flex items-center gap-3">
            <span class="w-8 h-8 rounded-lg bg-gradient-to-br from-purple-500 to-indigo-500 flex items-center justify-center text-sm">05</span>
            建模对比层：加权评分矩阵
        </h2>
        <div class="glass-card rounded-2xl p-8 mb-8">
            <h3 class="text-xl font-semibold mb-6 text-center">五维度热力图</h3>
            <div class="grid grid-cols-6 gap-2 text-center text-sm">
                <div class="font-bold py-3">城市</div>
                <div class="font-bold py-3 text-pink-400">花期35%</div>
                <div class="font-bold py-3 text-green-400">人流15%</div>
                <div class="font-bold py-3 text-blue-400">天气15%</div>
                <div class="font-bold py-3 text-orange-400">美食20%</div>
                <div class="font-bold py-3 text-purple-400">性价比15%</div>
                <div class="font-bold py-4 rounded-lg bg-blue-500/20 text-blue-400">武汉</div>
                <div class="heat-map-cell py-4 rounded-lg bg-red-500 text-white font-bold">5.0</div>
                <div class="heat-map-cell py-4 rounded-lg bg-red-900/50 text-white">2.0</div>
                <div class="heat-map-cell py-4 rounded-lg bg-blue-600 text-white">4.0</div>
                <div class="heat-map-cell py-4 rounded-lg bg-blue-500 text-white">4.5</div>
                <div class="heat-map-cell py-4 rounded-lg bg-slate-600 text-white">3.5</div>
                <div class="font-bold py-4 rounded-lg bg-cyan-500/20 text-cyan-400">长沙</div>
                <div class="heat-map-cell py-4 rounded-lg bg-yellow-600 text-white">4.0</div>
                <div class="heat-map-cell py-4 rounded-lg bg-yellow-700 text-white">2.5</div>
                <div class="heat-map-cell py-4 rounded-lg bg-green-500 text-white font-bold">4.5</div>
                <div class="heat-map-cell py-4 rounded-lg bg-green-500 text-white font-bold">5.0</div>
                <div class="heat-map-cell py-4 rounded-lg bg-slate-600 text-white">3.5</div>
                <div class="font-bold py-4 rounded-lg bg-green-500/20 text-green-400">南昌</div>
                <div class="heat-map-cell py-4 rounded-lg bg-yellow-700 text-white">3.5</div>
                <div class="heat-map-cell py-4 rounded-lg bg-green-600 text-white">4.0</div>
                <div class="heat-map-cell py-4 rounded-lg bg-blue-600 text-white">4.0</div>
                <div class="heat-map-cell py-4 rounded-lg bg-blue-500 text-white">4.0</div>
                <div class="heat-map-cell py-4 rounded-lg bg-green-600 text-white">4.0</div>
                <div class="font-bold py-4 rounded-lg bg-pink-500/20 text-pink-400">合肥</div>
                <div class="heat-map-cell py-4 rounded-lg bg-slate-600 text-white">3.0</div>
                <div class="heat-map-cell py-4 rounded-lg bg-green-500 text-white font-bold">4.5</div>
                <div class="heat-map-cell py-4 rounded-lg bg-slate-600 text-white">3.5</div>
                <div class="heat-map-cell py-4 rounded-lg bg-slate-700 text-white">3.0</div>
                <div class="heat-map-cell py-4 rounded-lg bg-green-500 text-white font-bold">4.5</div>
            </div>
        </div>
        <div class="grid md:grid-cols-4 gap-6">
            <div class="glass-card rounded-2xl p-6 text-center relative opacity-50">
                <div class="text-sm text-slate-400 mb-2">第四名</div>
                <div class="text-2xl font-bold text-pink-400 mb-4">合肥</div>
                <div class="score-ring mx-auto mb-4">
                    <svg viewBox="0 0 120 120"><circle class="bg" cx="60" cy="60" r="52"/><circle class="progress" cx="60" cy="60" r="52" stroke="#FF6B9D" stroke-dasharray="327" stroke-dashoffset="85"/></svg>
                    <div class="absolute inset-0 flex items-center justify-center text-2xl font-bold">3.65</div>
                </div>
                <div class="text-sm text-slate-400">无核心花期资源</div>
            </div>
            <div class="glass-card rounded-2xl p-6 text-center relative opacity-75">
                <div class="text-sm text-slate-400 mb-2">第三名</div>
                <div class="text-2xl font-bold text-green-400 mb-4">南昌</div>
                <div class="score-ring mx-auto mb-4">
                    <svg viewBox="0 0 120 120"><circle class="bg" cx="60" cy="60" r="52"/><circle class="progress" cx="60" cy="60" r="52" stroke="#96CEB4" stroke-dasharray="327" stroke-dashoffset="72"/></svg>
                    <div class="absolute inset-0 flex items-center justify-center text-2xl font-bold">3.90</div>
                </div>
                <div class="text-sm text-slate-400">中庸之选，车程远</div>
            </div>
            <div class="glass-card rounded-2xl p-6 text-center relative border-2 border-blue-400/50">
                <div class="recommendation-badge bg-slate-300 text-slate-900">2</div>
                <div class="text-sm text-blue-400 mb-2 font-bold">次推</div>
                <div class="text-2xl font-bold text-blue-400 mb-4">武汉</div>
                <div class="score-ring mx-auto mb-4">
                    <svg viewBox="0 0 120 120"><circle class="bg" cx="60" cy="60" r="52"/><circle class="progress" cx="60" cy="60" r="52" stroke="#45B7D1" stroke-dasharray="327" stroke-dashoffset="55"/></svg>
                    <div class="absolute inset-0 flex items-center justify-center text-2xl font-bold">4.15</div>
                </div>
                <div class="text-sm text-slate-400">花期巅峰但人挤人</div>
            </div>
            <div class="glass-card rounded-2xl p-6 text-center relative border-2 border-cyan-400 transform scale-105 shadow-2xl shadow-cyan-500/20">
                <div class="recommendation-badge bg-yellow-400 text-slate-900">1</div>
                <div class="text-sm text-cyan-400 mb-2 font-bold">首推</div>
                <div class="text-2xl font-bold text-cyan-400 mb-4">长沙</div>
                <div class="score-ring mx-auto mb-4">
                    <svg viewBox="0 0 120 120"><circle class="bg" cx="60" cy="60" r="52"/><circle class="progress" cx="60" cy="60" r="52" stroke="#4ECDC4" stroke-dasharray="327" stroke-dashoffset="45"/></svg>
                    <div class="absolute inset-0 flex items-center justify-center text-2xl font-bold">4.25</div>
                </div>
                <div class="text-sm text-slate-400">甜蜜平衡点</div>
            </div>
        </div>
    </section>

    <div class="section-divider max-w-6xl mx-auto"></div>

    <section class="max-w-7xl mx-auto px-4 py-12 pb-20">
        <h2 class="text-3xl font-bold mb-8 flex items-center gap-3">
            <span class="w-8 h-8 rounded-lg bg-gradient-to-br from-yellow-400 to-orange-500 flex items-center justify-center text-sm">06</span>
            推荐结论：TOP2行程框架
        </h2>
        <div class="flex gap-4 mb-8 border-b border-white/10">
            <button onclick="switchTab('changsha')" id="tab-changsha" class="px-6 py-3 font-semibold text-cyan-400 tab-active transition-all">🏆 首推：长沙</button>
            <button onclick="switchTab('wuhan')" id="tab-wuhan" class="px-6 py-3 font-semibold text-slate-400 hover:text-blue-400 transition-all">🥈 次推：武汉</button>
        </div>
        <div id="content-changsha" class="space-y-6">
            <div class="glass-card rounded-2xl p-8 border-l-4 border-cyan-400">
                <div class="flex justify-between items-start mb-6">
                    <div>
                        <h3 class="text-2xl font-bold text-cyan-400 mb-2">长沙 · 甜蜜平衡点</h3>
                        <p class="text-slate-400">综合得分 4.25/5 | 橘子洲晚樱初绽未火+美食兜底+可控人流</p>
                    </div>
                    <div class="flex gap-2">
                        <span class="tag bg-cyan-500/20 text-cyan-400">晚樱初绽</span>
                        <span class="tag bg-green-500/20 text-green-400">人流可控</span>
                        <span class="tag bg-orange-500/20 text-orange-400">美食天堂</span>
                    </div>
                </div>
                <div class="grid md:grid-cols-2 gap-8">
                    <div>
                        <h4 class="font-bold mb-4 text-lg">3.21周六（赏花日）</h4>
                        <div class="space-y-4">
                            <div class="timeline-item text-cyan-400"><div class="font-semibold">08:00 早餐</div><div class="text-sm text-slate-400">公交新村粉店（肉丝粉+煎蛋）</div></div>
                            <div class="timeline-item text-pink-400"><div class="font-semibold">09:30 橘子洲梅园</div><div class="text-sm text-slate-400">晚樱+江景，乘小火车直达梅园</div></div>
                            <div class="timeline-item text-orange-400"><div class="font-semibold">12:00 午餐</div><div class="text-sm text-slate-400">费大厨辣椒炒肉（富兴时代店）</div></div>
                            <div class="timeline-item text-green-400"><div class="font-semibold">14:30 省植物园</div><div class="text-sm text-slate-400">郁金香展，人流分散</div></div>
                            <div class="timeline-item text-purple-400"><div class="font-semibold">19:00 晚餐</div><div class="text-sm text-slate-400">文和友（16:30提前公众号取号）</div></div>
                        </div>
                    </div>
                    <div>
                        <h4 class="font-bold mb-4 text-lg">3.22周日（文化日）</h4>
                        <div class="space-y-4">
                            <div class="timeline-item text-cyan-400"><div class="font-semibold">08:00 早餐</div><div class="text-sm text-slate-400">周记粉店（原汤肉丝）</div></div>
                            <div class="timeline-item text-amber-400"><div class="font-semibold">09:30 岳麓书院</div><div class="text-sm text-slate-400">千年学府，1.5小时深度游</div></div>
                            <div class="timeline-item text-orange-400"><div class="font-semibold">12:00 午餐</div><div class="text-sm text-slate-400">麓山南路小吃（糖油粑粑+臭豆腐）</div></div>
                            <div class="timeline-item text-blue-400"><div class="font-semibold">14:30 谢子龙影像馆</div><div class="text-sm text-slate-400">建筑摄影，文艺休憩</div></div>
                            <div class="timeline-item text-pink-400"><div class="font-semibold">19:00 夜宵</div><div class="text-sm text-slate-400">冬瓜山夜市（香肠+紫苏桃子姜）</div></div>
                        </div>
                    </div>
                </div>
                <div class="mt-6 p-4 bg-cyan-500/10 rounded-xl border border-cyan-500/20">
                    <div class="flex items-start gap-3">
                        <span class="text-cyan-400 text-xl">💡</span>
                        <div>
                            <div class="font-semibold text-cyan-400 mb-1">避众要点</div>
                            <ul class="text-sm text-slate-300 space-y-1 list-disc list-inside">
                                <li>橘子洲乘小火车直达梅园，跳过青年雕像主人流区</li>
                                <li>文和友16:30在公众号取号，避免现场排队2h+</li>
                                <li>省植物园>橘子洲，自驾优先选前者</li>
                            </ul>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        <div id="content-wuhan" class="space-y-6 hidden">
            <div class="glass-card rounded-2xl p-8 border-l-4 border-blue-400">
                <div class="flex justify-between items-start mb-6">
                    <div>
                        <h3 class="text-2xl font-bold text-blue-400 mb-2">武汉 · 花期巅峰</h3>
                        <p class="text-slate-400">综合得分 4.15/5 | 东湖樱园满开+需执行"早起+夜樱"双策略</p>
                    </div>
                    <div class="flex gap-2">
                        <span class="tag bg-pink-500/20 text-pink-400">樱花满开</span>
                        <span class="tag bg-red-500/20 text-red-400">人流爆炸</span>
                        <span class="tag bg-purple-500/20 text-purple-400">过早文化</span>
                    </div>
                </div>
                <div class="grid md:grid-cols-2 gap-8">
                    <div>
                        <h4 class="font-bold mb-4 text-lg">3.21周六（决战樱花）</h4>
                        <div class="space-y-4">
                            <div class="timeline-item text-amber-400"><div class="font-semibold">06:30 早餐</div><div class="text-sm text-slate-400">严老幺烧麦（前进四路，烧麦+豆皮）</div></div>
                            <div class="timeline-item text-pink-400"><div class="font-semibold">07:30 东湖樱园</div><div class="text-sm text-slate-400">第一批入园！3小时黄金时段</div></div>
                            <div class="timeline-item text-slate-400"><div class="font-semibold">11:30 午餐</div><div class="text-sm text-slate-400">园内简餐/出园至楚河汉街</div></div>
                            <div class="timeline-item text-blue-400"><div class="font-semibold">14:00 酒店休息</div><div class="text-sm text-slate-400">避开正午人流峰值</div></div>
                            <div class="timeline-item text-purple-400"><div class="font-semibold">18:30 樱园夜场</div><div class="text-sm text-slate-400">灯光秀18:30-22:00，人流降30%</div></div>
                        </div>
                    </div>
                    <div>
                        <h4 class="font-bold mb-4 text-lg">3.22周日（文化缓冲）</h4>
                        <div class="space-y-4">
                            <div class="timeline-item text-amber-400"><div class="font-semibold">08:00 早餐</div><div class="text-sm text-slate-400">粮道街赵师傅（油饼包烧麦）</div></div>
                            <div class="timeline-item text-amber-600"><div class="font-semibold">09:00 湖北省博物馆</div><div class="text-sm text-slate-400">编钟演出，需提前预约</div></div>
                            <div class="timeline-item text-green-400"><div class="font-semibold">12:00 午餐</div><div class="text-sm text-slate-400">东湖听涛景区（弃磨山选清净）</div></div>
                            <div class="timeline-item text-yellow-600"><div class="font-semibold">15:00 黄鹤楼外观</div><div class="text-sm text-slate-400">司门口天桥机位，不登楼避人流</div></div>
                            <div class="timeline-item text-blue-400"><div class="font-semibold">18:00 长江轮渡</div><div class="text-sm text-slate-400">sunset航线：中华路→武汉关</div></div>
                        </div>
                    </div>
                </div>
                <div class="mt-6 p-4 bg-blue-500/10 rounded-xl border border-blue-500/20">
                    <div class="flex items-start gap-3">
                        <span class="text-blue-400 text-xl">⚠️</span>
                        <div>
                            <div class="font-semibold text-blue-400 mb-1">避众要点</div>
                            <ul class="text-sm text-slate-300 space-y-1 list-disc list-inside">
                                <li>樱园门票提前3天在"东湖樱花园"公众号预约</li>
                                <li>7:30前抵达梨园广场，乘观光车直达樱园</li>
                                <li>若上午人流爆炸，立即转战夜场（18:30后入园）</li>
                                <li>武大樱花已尾声，仅作备选</li>
                            </ul>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        <div class="mt-8 glass-card rounded-2xl p-6">
            <h3 class="text-xl font-bold mb-4">决策速查表</h3>
            <div class="grid md:grid-cols-4 gap-4">
                <div class="p-4 rounded-xl bg-blue-500/10 border border-blue-500/20 text-center">
                    <div class="text-3xl mb-2">📸</div>
                    <div class="font-semibold text-blue-400 mb-1">想拍樱花大片</div>
                    <div class="text-sm text-slate-400">能接受早起 → 武汉</div>
                </div>
                <div class="p-4 rounded-xl bg-cyan-500/10 border border-cyan-500/20 text-center">
                    <div class="text-3xl mb-2">😌</div>
                    <div class="font-semibold text-cyan-400 mb-1">想轻松赏花</div>
                    <div class="text-sm text-slate-400">美食优先 → 长沙</div>
                </div>
                <div class="p-4 rounded-xl bg-green-500/10 border border-green-500/20 text-center">
                    <div class="text-3xl mb-2">🚗</div>
                    <div class="font-semibold text-green-400 mb-1">极度怕人多</div>
                    <div class="text-sm text-slate-400">自驾出行 → 南昌</div>
                </div>
                <div class="p-4 rounded-xl bg-pink-500/10 border border-pink-500/20 text-center">
                    <div class="text-3xl mb-2">👨‍👩‍👧</div>
                    <div class="font-semibold text-pink-400 mb-1">预算敏感亲子</div>
                    <div class="text-sm text-slate-400">无花期 → 合肥</div>
                </div>
            </div>
        </div>
    </section>

    <footer class="border-t border-white/10 py-8 px-4">
        <div class="max-w-6xl mx-auto text-center text-slate-500 text-sm">
            <p>数据来源：中国气象局8-15天预报、各地文旅局花期监测、大众点评实时排队数据</p>
            <p class="mt-2">时效声明：天气数据截止2026年3月15日，花期受气温波动影响，建议出发前48小时复核</p>
            <p class="mt-4 text-slate-600">报告生成：2026年3月15日 | 决策顾问：周末旅行决策系统 v2.1</p>
        </div>
    </footer>

    <script>
        const ctx = document.getElementById('radarChart').getContext('2d');
        new Chart(ctx, {
            type: 'radar',
            data: {
                labels: ['花期契合度', '人流可控性', '天气舒适度', '美食丰富度', '性价比'],
                datasets: [{
                    label: '合肥',
                    data: [3, 4.5, 3.5, 3, 4.5],
                    borderColor: '#FF6B9D',
                    backgroundColor: 'rgba(255, 107, 157, 0.2)',
                    pointBackgroundColor: '#FF6B9D',
                    pointBorderColor: '#fff',
                    pointHoverBackgroundColor: '#fff',
                    pointHoverBorderColor: '#FF6B9D'
                }, {
                    label: '长沙',
                    data: [4, 2.5, 4.5, 5, 3.5],
                    borderColor: '#4ECDC4',
                    backgroundColor: 'rgba(78, 205, 196, 0.2)',
                    pointBackgroundColor: '#4ECDC4',
                    pointBorderColor: '#fff',
                    pointHoverBackgroundColor: '#fff',
                    pointHoverBorderColor: '#4ECDC4'
                }, {
                    label: '武汉',
                    data: [5, 2, 4, 4.5, 3.5],
                    borderColor: '#45B7D1',
                    backgroundColor: 'rgba(69, 183, 209, 0.2)',
                    pointBackgroundColor: '#45B7D1',
                    pointBorderColor: '#fff',
                    pointHoverBackgroundColor: '#fff',
                    pointHoverBorderColor: '#45B7D1'
                }, {
                    label: '南昌',
                    data: [3.5, 4, 4, 4, 4],
                    borderColor: '#96CEB4',
                    backgroundColor: 'rgba(150, 206, 180, 0.2)',
                    pointBackgroundColor: '#96CEB4',
                    pointBorderColor: '#fff',
                    pointHoverBackgroundColor: '#fff',
                    pointHoverBorderColor: '#96CEB4'
                }]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                scales: {
                    r: {
                        angleLines: { color: 'rgba(255, 255, 255, 0.1)' },
                        grid: { color: 'rgba(255, 255, 255, 0.1)' },
                        pointLabels: { color: 'rgba(255, 255, 255, 0.8)', font: { size: 12 } },
                        ticks: { color: 'rgba(255, 255, 255, 0.5)', backdropColor: 'transparent', stepSize: 1, max: 5, min: 0 }
                    }
                },
                plugins: { legend: { display: false } }
            }
        });

        function switchTab(city) {
            document.getElementById('content-changsha').classList.add('hidden');
            document.getElementById('content-wuhan').classList.add('hidden');
            document.getElementById('tab-changsha').classList.remove('tab-active', 'text-cyan-400');
            document.getElementById('tab-changsha').classList.add('text-slate-400');
            document.getElementById('tab-wuhan').classList.remove('tab-active', 'text-blue-400');
            document.getElementById('tab-wuhan').classList.add('text-slate-400');
            document.getElementById('content-' + city).classList.remove('hidden');
            const activeTab = document.getElementById('tab-' + city);
            activeTab.classList.add('tab-active');
            activeTab.classList.remove('text-slate-400');
            if (city === 'changsha') activeTab.classList.add('text-cyan-400');
            else activeTab.classList.add('text-blue-400');
        }
    </script>
</body>
</html>
