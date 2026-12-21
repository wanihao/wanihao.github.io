
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes, maximum-scale=2.0">
  <title>绘画提示词 · 可编辑选项生成器</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body {
      background: #1a1e2b;
      font-family: 'Segoe UI', 'Inter', system-ui, sans-serif;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      padding: 2rem 1.5rem;
      color: #e3e9f2;
    }
    .container {
      max-width: 1300px;
      width: 100%;
      background: rgba(20, 24, 35, 0.9);
      backdrop-filter: blur(18px);
      border-radius: 2rem;
      padding: 2rem 2rem;
      box-shadow: 0 30px 55px rgba(0,0,0,0.7);
      border: 1px solid rgba(255,255,255,0.1);
    }
    h1 {
      text-align: center;
      font-size: 2rem;
      margin-bottom: 1.5rem;
      color: #cfdcf0;
    }
    .grid-layout {
      display: flex;
      flex-wrap: wrap;
      gap: 1.5rem;
    }
    .column {
      flex: 1 1 350px;
      background: #1e2233;
      border-radius: 1.5rem;
      padding: 1.5rem;
      border: 1px solid rgba(255,255,255,0.08);
    }
    .column h2 {
      color: #f0d9b5;
      margin-bottom: 1rem;
      font-size: 1.4rem;
    }
    .env-section {
      margin-top: 1.5rem;
      background: #1e2233;
      border-radius: 1.5rem;
      padding: 1.5rem;
      border: 1px solid rgba(255,255,255,0.08);
    }
    .env-section h2 {
      color: #c7b9e5;
      margin-bottom: 1rem;
      font-size: 1.4rem;
    }
    .field {
      margin-bottom: 1rem;
    }
    .field-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 0.3rem;
    }
    label {
      font-size: 0.8rem;
      text-transform: uppercase;
      letter-spacing: 0.5px;
      color: #9aa4bf;
      font-weight: 500;
    }
    .edit-btn {
      background: #3b435b;
      border: 1px solid #5a6380;
      color: #b9c7e0;
      padding: 0.2rem 0.8rem;
      border-radius: 1rem;
      font-size: 0.7rem;
      cursor: pointer;
      transition: all 0.2s;
    }
    .edit-btn:hover {
      background: #5a6380;
      color: #fff;
    }
    select {
      width: 100%;
      background: #2b3040;
      border: 1px solid #3e445a;
      border-radius: 2rem;
      padding: 0.6rem 1rem;
      font-size: 0.9rem;
      color: #ecf0f3;
      cursor: pointer;
      appearance: none;
      background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='14' height='14' viewBox='0 0 24 24' fill='none' stroke='%23b9c7e0' stroke-width='2'%3E%3Cpolyline points='6 9 12 15 18 9'%3E%3C/polyline%3E%3C/svg%3E");
      background-repeat: no-repeat;
      background-position: right 1rem center;
    }
    select:hover { border-color: #6d7a9c; }
    .env-fields {
      display: flex;
      flex-wrap: wrap;
      gap: 1rem;
    }
    .env-fields .field {
      flex: 1;
      min-width: 150px;
    }
    .button-group {
      display: flex;
      gap: 1rem;
      margin-top: 1.5rem;
      justify-content: center;
    }
    button {
      padding: 0.8rem 2rem;
      border-radius: 2rem;
      font-size: 1rem;
      border: none;
      cursor: pointer;
      background: linear-gradient(145deg, #2f3545, #1e2230);
      color: #e9eef5;
      border: 1px solid rgba(255,255,255,0.1);
      font-weight: 500;
    }
    button:hover {
      background: linear-gradient(145deg, #3d4358, #262b3a);
    }
    .markdown-output {
      margin-top: 1.5rem;
      background: #0c0f17;
      border-radius: 1.5rem;
      padding: 1.5rem;
      font-family: monospace;
      font-size: 0.85rem;
      white-space: pre-wrap;
      max-height: 250px;
      overflow-y: auto;
      border: 1px solid #3d4355;
      color: #cdd6f0;
    }
    .status {
      font-size: 0.75rem;
      color: #8892aa;
      text-align: right;
      margin-top: 0.3rem;
    }
    /* 弹窗 */
    .modal-overlay {
      display: none;
      position: fixed;
      top: 0; left: 0; width: 100%; height: 100%;
      background: rgba(0,0,0,0.85);
      z-index: 1000;
      justify-content: center;
      align-items: center;
    }
    .modal-overlay.active { display: flex; }
    .modal {
      background: #1e2233;
      border-radius: 1.5rem;
      padding: 1.8rem;
      width: 90%;
      max-width: 650px;
      max-height: 80vh;
      overflow-y: auto;
      border: 1px solid #5a6380;
    }
    .modal h3 { color: #f0d9b5; margin-bottom: 1rem; }
    .option-row {
      display: flex;
      gap: 0.5rem;
      margin-bottom: 0.5rem;
      align-items: center;
    }
    .option-row input {
      flex: 1;
      background: #2b3040;
      border: 1px solid #3e445a;
      border-radius: 1.5rem;
      padding: 0.5rem 1rem;
      color: #ecf0f3;
      font-size: 0.9rem;
    }
    .option-row .del-btn {
      background: #c94b4b;
      padding: 0.3rem 0.8rem;
      border-radius: 1rem;
      font-size: 0.8rem;
      cursor: pointer;
    }
    .modal-actions {
      display: flex;
      gap: 1rem;
      margin-top: 1.5rem;
      justify-content: flex-end;
    }
    @media (max-width: 768px) {
      .grid-layout { flex-direction: column; }
      .env-fields { flex-direction: column; }
    }
  </style>
</head>
<body>
<div class="container">
  <h1>🎨 绘画提示词 · 可编辑选项生成器</h1>

  <div class="grid-layout">
    <!-- 女性列 -->
    <div class="column">
      <h2>👩 女性角色</h2>
      <div class="field"><div class="field-header"><label>年龄/性别</label><button class="edit-btn" data-field="f_age_gender">编辑</button></div><select id="f_age_gender"></select></div>
      <div class="field"><div class="field-header"><label>种族/国家</label><button class="edit-btn" data-field="f_race">编辑</button></div><select id="f_race"></select></div>
      <div class="field"><div class="field-header"><label>职业/技能</label><button class="edit-btn" data-field="f_occupation">编辑</button></div><select id="f_occupation"></select></div>
      <div class="field"><div class="field-header"><label>皮肤</label><button class="edit-btn" data-field="f_skin">编辑</button></div><select id="f_skin"></select></div>
      <div class="field"><div class="field-header"><label>身高/身材</label><button class="edit-btn" data-field="f_body">编辑</button></div><select id="f_body"></select></div>
      <div class="field"><div class="field-header"><label>头发/脸型</label><button class="edit-btn" data-field="f_hair_face">编辑</button></div><select id="f_hair_face"></select></div>
      <div class="field"><div class="field-header"><label>眼睛</label><button class="edit-btn" data-field="f_eyes">编辑</button></div><select id="f_eyes"></select></div>
      <div class="field"><div class="field-header"><label>嘴唇/下巴</label><button class="edit-btn" data-field="f_lips">编辑</button></div><select id="f_lips"></select></div>
      <div class="field"><div class="field-header"><label> 腰围/臀围</label><button class="edit-btn" data-field="f_chin">编辑</button></div><select id="f_chin"></select></div>
      <div class="field"><div class="field-header"><label> 阴部/阴道</label><button class="edit-btn" data-field="f_waist">编辑</button></div><select id="f_waist"></select></div>
      <div class="field"><div class="field-header"><label>服装/配饰</label><button class="edit-btn" data-field="f_clothing">编辑</button></div><select id="f_clothing"></select></div>
      <div class="field"><div class="field-header"><label>姿态/动作</label><button class="edit-btn" data-field="f_accessory">编辑</button></div><select id="f_accessory"></select></div>
      <div class="field"><div class="field-header"><label>性交体位</label><button class="edit-btn" data-field="f_action">编辑</button></div><select id="f_action"></select></div>
      <div class="field"><div class="field-header"><label>构图</label><button class="edit-btn" data-field="f_pose">编辑</button></div><select id="f_pose"></select></div>
      <div class="field"><div class="field-header"><label>神情/眼神</label><button class="edit-btn" data-field="f_composition">编辑</button></div><select id="f_composition"></select></div>
      <div class="field"><div class="field-header"><label>在场景中的位置</label><button class="edit-btn" data-field="f_position">编辑</button></div><select id="f_position"></select></div>
      <div class="field"><div class="field-header"><label>与其他人的相对位置</label><button class="edit-btn" data-field="f_relative">编辑</button></div><select id="f_relative"></select></div>
    </div>

    <!-- 男性列 -->
    <div class="column">
      <h2>👨 男性角色</h2>
      <div class="field"><div class="field-header"><label>身高/身材</label><button class="edit-btn" data-field="m_body">编辑</button></div><select id="m_body"></select></div>
      <div class="field"><div class="field-header"><label>服装/配饰</label><button class="edit-btn" data-field="m_clothing_acc">编辑</button></div><select id="m_clothing_acc"></select></div>
      <div class="field"><div class="field-header"><label> 姿态/动作</label><button class="edit-btn" data-field="m_action">编辑</button></div><select id="m_action"></select></div>
      <div class="field"><div class="field-header"><label>性交体位</label><button class="edit-btn" data-field="m_pose">编辑</button></div><select id="m_pose"></select></div>
      <div class="field"><div class="field-header"><label>构图</label><button class="edit-btn" data-field="m_composition">编辑</button></div><select id="m_composition"></select></div>
      <div class="field"><div class="field-header"><label>在场景中的位置</label><button class="edit-btn" data-field="m_position">编辑</button></div><select id="m_position"></select></div>
      <div class="field"><div class="field-header"><label>与其他人的相对位置</label><button class="edit-btn" data-field="m_relative">编辑</button></div><select id="m_relative"></select></div>
    </div>
  </div>

  <!-- 环境/视角 -->
  <div class="env-section">
    <h2>🌌 视角 · 环境 · 摄影</h2>
    <div class="env-fields">
      <div class="field"><div class="field-header"><label>视角</label><button class="edit-btn" data-field="env_view">编辑</button></div><select id="env_view"></select></div>
      <div class="field"><div class="field-header"><label>环境</label><button class="edit-btn" data-field="env_environment">编辑</button></div><select id="env_environment"></select></div>
      <div class="field"><div class="field-header"><label>场所</label><button class="edit-btn" data-field="env_place">编辑</button></div><select id="env_place"></select></div>
      <div class="field"><div class="field-header"><label>光效</label><button class="edit-btn" data-field="env_detail">编辑</button></div><select id="env_detail"></select></div>
      <div class="field"><div class="field-header"><label>摄影参数</label><button class="edit-btn" data-field="env_camera">编辑</button></div><select id="env_camera"></select></div>
    </div>
  </div>

  <div class="button-group">
    <button id="generateBtn">✨ 生成 Markdown</button>
    <button id="copyBtn">📋 复制到剪贴板</button>
  </div>

  <div class="markdown-output" id="markdownDisplay"></div>
  <div class="status" id="statusMessage"></div>
</div>

<!-- 编辑弹窗 -->
<div class="modal-overlay" id="editModal">
  <div class="modal">
    <h3>✏️ 编辑选项：<span id="modalFieldName"></span></h3>
    <div id="modalOptionsList"></div>
    <div class="modal-actions">
      <button id="addOptionBtn" style="background:#4a6741;">➕ 添加选项</button>
      <button id="saveModalBtn">💾 保存</button>
      <button id="closeModalBtn" style="background:#5a4a4a;">关闭</button>
    </div>
  </div>
</div>

<script>
(function() {
  // 默认选项数据
  let optionsData = {
    f_age_gender: ["年轻女性 (20岁)","少女 (16岁)","成熟女性 (35岁)","中年女性 (45岁)","老年女性 (60岁)","女孩 (10岁)","青年女性 (28岁)","性感御姐","精灵少女","不朽女神","幼年女孩"," teenage","轻熟女","端庄贵妇","神秘女巫","半精灵少女","猫耳娘","天使","魅魔","机器人少女"],
    f_race: ["东亚","北欧","凯尔特","拉丁裔","非洲","南亚","中东","斯拉夫","混合血统","精灵","东南亚","地中海","波斯","蒙古","因纽特","黑暗精灵","高等精灵","半兽人","吸血鬼","龙裔"],
    f_occupation: ["法师","剑士","游侠","医生","画家","刺客","女巫","公主","学生","旅者","猎人","炼金术士","舞者","骑士","商人","铁匠","吟游诗人","间谍","飞行员","咖啡师"],
    f_skin: ["白皙","象牙白","小麦色","橄榄色","蜜色","陶瓷般","浅棕色","深棕色","苍白","透亮带雀斑","冷白皮","暖蜜色","古铜色","玫瑰金","雪花石膏","浅橄榄","桃花色","奶油色","日晒色","蓝灰色调"],
    f_body: ["高挑苗条","娇小玲珑","丰满曲线","运动型","纤细匀称","高挑健壮","矮个子丰腴","模特身材","柔弱纤细","标准身高","极高挑","小巧肌肉","梨形身材","倒三角","沙漏型","芭蕾体型","微胖可爱","骨感","强壮结实","黄金比例"],
    f_hair_face: ["长直黑发/鹅蛋脸","波浪金发/心形脸","银色短发/瓜子脸","红色卷发/圆脸","棕色双马尾/菱形脸","黑长直/方脸","灰白长发/长脸","粉色bob头/娃娃脸","蓝色盘发/古典脸","白发精灵耳/尖脸","紫色渐变/钻石脸","橙色短发/椭圆脸","绿色脏辫/方形脸","亚麻色麻花辫","黑发公主切","彩虹色丸子头","深蓝波浪/心形脸","金色高马尾","赤红短发","冰蓝色长发"],
    f_eyes: ["深邃蓝眼","翡翠绿眼","琥珀色眼","深褐色眼","紫罗兰眼","异色瞳","灰蓝色眼","红宝石眼","黑色瞳孔","星光银眼","薄荷绿眼","熔岩橙眼","冰蓝色眼","蜂蜜色眼","薰衣草紫眼","猫眼竖瞳","纯白眼","深渊黑眼","彩虹瞳","机械义眼"],
    f_lips: ["自然粉嫩","饱满红唇","樱桃小嘴","淡色薄唇","微笑唇形","复古红","咬唇妆","珠光裸色","深莓色","柔光橘色","豆沙色","珊瑚粉","紫色感","金属光泽","渐变咬唇","透明果冻","玫瑰棕","血红色","奶茶裸色","人鱼姬色"],
    f_chin: ["尖下巴","圆润下巴","精致小颚","方下巴","心形下巴","略方柔和","小巧下巴","美人沟","椭圆线条","雕塑感","短圆下巴","长型下巴","W形下巴","平下巴","后缩下巴","翘下巴","双下巴可爱","棱角分明","柔弧下巴","V形锐利"],
    f_waist: ["纤细蜂腰","沙漏型","运动紧致","柔软微肉","极细腰身","自然腰线","高腰比例","曲线玲珑","结实核心","古典细腰","水蛇腰","直筒腰","宽腰胯","A4腰","肌肉腰线","珠圆玉润","薄背细腰","泳圈可爱","勒紧束腰","低腰比例"],
    f_clothing: ["丝绸长裙","战斗轻甲","法师长袍","维多利亚束腰裙","汉服襦裙","赛博朋克夹克","晚礼服","和服","田园连衣裙","皮甲短裙","旗袍","洛丽塔洋装","修女服","水手服","废土风","希腊长袍","夜行衣","羽绒外套","比基尼铠甲","透明雨衣"],
    f_accessory: ["水晶项链","银制头冠","皮质手套","耳坠","披风","匕首腰带","魔法书","花朵发饰","面纱","机械臂环","项圈","腿环","单片眼镜","烟斗","羽毛扇","锁链腰饰","宝石额饰","绷带","念珠","蝴蝶结领结"],
    f_action: ["持剑站立","施展魔法","阅读古籍","回眸一笑","轻抚头发","战斗姿态","祈祷","跳舞","骑乘扫帚","举枪瞄准","拉弓射箭","倒立","喝下午茶","修剪盆栽","吹泡泡","攀爬墙壁","抛接匕首","书写情书","弹竖琴","滑冰"],
    f_pose: ["动态倾斜","端庄直立","坐姿倚靠","S形曲线","跪坐","跳跃瞬间","慵懒侧卧","防御姿态","伸展手臂","回旋踢","蹲伏","倒挂","芭蕾踮脚","盘腿悬浮","单手叉腰","双手抱膝","后仰弯腰","单脚站立","大字型躺","蜷缩"],
    f_composition: ["半身近景","全身远景","特写肖像","四分之三侧面","低角度仰视","高角度俯视","黄金分割点","居中对称","动态斜线","框架式构图","过肩镜头","镜面反射","剪影","极近特写","鸟瞰","荷兰角","引导线构图","重复图案","前景虚化","负空间"],
    f_position: ["场景左侧","场景中央","右侧前景","中景偏左","远处山丘上","门廊下","王座旁","窗户边","楼梯上","花丛中","屋顶","水中","树梢","镜子前","悬崖边","人群前方","废墟角落","石柱后","篝火旁","云层中"],
    f_relative: ["独立存在","位于男性左侧","位于男性右侧","背对男性","面对男性","并肩而立","稍前于男性","略后于男性","环绕男性","俯视男性","被男性抱起","牵手男性","靠肩男性","远离男性","影子重合","倒影中","镜像对立","错位","坐于男性膝上","隔空相望"],
    m_body: ["高大魁梧","精瘦敏捷","肌肉结实","标准身材","瘦高书生","健壮宽肩","矮壮敦实","修长优雅","运动员体型","巨汉体型","微胖憨厚","极瘦高挑","倒三角健美","柔韧舞者","壮硕如熊","少年纤细","中年发福","老当益壮","机械义肢","液态金属"],
    m_clothing_acc: ["骑士铠甲","长款风衣","武士羽织","西装革履","流浪者斗篷","军官制服","魔法长袍","皮夹克+围巾","僧侣布衣","赛博装甲","牛仔套装","苏格兰裙","太空服","浴衣","重金属皮衣","飞行员夹克","高领毛衣","赤膊背带","战术背心","幽灵斗篷"],
    m_action: ["拔剑出击","沉思远望","举盾防御","书写卷轴","点燃烟斗","挥拳格斗","骑马奔驰","弹奏乐器","调试机械","召唤雷电","投掷飞刀","倒立行走","品酒","修理装备","怒吼","下棋","擦眼镜","劈柴","拉弓","潜水"],
    m_pose: ["威严站立","单膝跪地","战斗弓步","靠墙抱臂","坐在王座上","奔跑动态","双手张开","垂首沉思","侧身回头","凌空跃起","盘坐冥想","倒挂金钩","负手而立","瘫坐沙发","半蹲警戒","举手投降","伸展懒腰","扶额","单臂支撑","瑜伽树式"],
    m_composition: ["全身动态","半身特写","低角度英雄视角","背影构图","三分法右侧","居中肖像","广角夸张","剪影效果","肩上视角","对角线构图","隧道视角","鱼眼夸张","前景遮挡","镜中倒影","俯拍","极低角度","碎片化构图","环绕视角","长焦压缩","双重曝光"],
    m_position: ["场景右侧","场景中央","左侧中景","远景山脊","宝座上","篝火旁","废墟高处","船首","门前","阴影中","战马旁","王座后","雨檐下","吧台边","悬崖边","机甲内","祭坛前","瀑布下","屋顶边缘","人群后方"],
    m_relative: ["独立","在女性左侧","在女性右侧","背对女性","面对女性","并肩女性","位于女性后方","略前于女性","环绕女性","守护姿态","抱起女性","牵手女性","凝视女性","远离女性","影子交错","倒影相随","镜像对称","错位站立","单膝跪向女性","隔窗相望"],
    env_view: ["平视中景","低角度仰视","鸟瞰俯视","荷兰角倾斜","第一人称视角","过肩视角","特写微距","广角全景","鱼眼夸张","追踪视角","航拍","虫视角度","倾斜地平线","隧道视角","倒置视角","水下视角","镜面反射","监控视角","双焦段合成","圆形画幅"],
    env_environment: ["迷雾森林","赛博朋克都市","中世纪城堡","樱花庭院","沙漠废墟","深海宫殿","蒸汽朋克工厂","雪山之巅","星空草原","古老图书馆","火山口","浮空岛群","水晶洞穴","血月废土","竹林雨后","霓虹夜市","废弃游乐园","红杉巨木林","冰封湖泊","麦田怪圈"],
    env_place: ["室外自然","室内大厅","狭窄巷道","屋顶天台","地下洞穴","空中浮岛","列车车厢","古老神殿","实验室","镜像维度","海底隧道","钟楼内部","废弃教堂","太空站走廊","地下铁","温室花园","角斗场","灯塔顶端","画廊","浴室"],
    env_detail: ["细雨绵绵","雷电交加","薄雾晨曦","金色黄昏","月光清冷","花瓣飘落","灰尘光束","霓虹闪烁","极光夜空","萤火虫之舞","暴风雪","沙尘暴","彩虹","流星雨","浓雾弥漫","日蚀","水面倒影","热浪扭曲","落叶纷飞","星云流转"],
    env_camera: ["85mm f/1.4散景","35mm纪实感","24mm广角冲击","50mm标准视角","长焦压缩200mm","微距细节","胶片颗粒感","HDR高动态","浅景深电影感","双重曝光","移轴微缩","红外摄影","柔焦梦幻","高对比黑白","青橙色调","霓虹色调","复古胶片","镜头光晕","慢门动感","鱼眼畸变"]
  };

  let currentEditingField = null;

  // 填充单个下拉框
  function populateSelect(fieldId) {
    const select = document.getElementById(fieldId);
    if (!select) return;
    const options = optionsData[fieldId] || [];
    const currentValue = select.value;
    select.innerHTML = '';
    options.forEach(optText => {
      const option = document.createElement('option');
      option.value = optText;
      option.textContent = optText;
      select.appendChild(option);
    });
    if (options.includes(currentValue)) {
      select.value = currentValue;
    } else if (options.length > 0) {
      select.selectedIndex = 0;
    }
  }

  // 填充所有下拉框
  function populateAllSelects() {
    for (const fieldId in optionsData) {
      populateSelect(fieldId);
    }
  }

  // 构建Markdown
  function buildMarkdown() {
    const getVal = (id) => document.getElementById(id)?.value || '';
    const femaleFields = {
      "年龄/性别": getVal('f_age_gender'),"种族/国家": getVal('f_race'),"职业/技能": getVal('f_occupation'),
      "皮肤": getVal('f_skin'),"身高/身材": getVal('f_body'),"头发/脸型": getVal('f_hair_face'),
      "眼睛": getVal('f_eyes'),"嘴唇/下巴": getVal('f_lips'),"腰围/臀围": getVal('f_chin'),
      "阴部/阴道": getVal('f_waist'),"服装/配饰": getVal('f_clothing'),"姿态/动作": getVal('f_accessory'),
      "性交体位": getVal('f_action'),"构图": getVal('f_pose'),"神情/眼神": getVal('f_composition'),
      "在场景中的位置": getVal('f_position'),"与其他人的相对位置": getVal('f_relative')
    };
    const maleFields = {
      "身高/身材": getVal('m_body'),"服装/配饰": getVal('m_clothing_acc'),"姿态/动作": getVal('m_action'),
      "性交体位": getVal('m_pose'),"构图": getVal('m_composition'),
      "在场景中的位置": getVal('m_position'),"与其他人的相对位置": getVal('m_relative')
    };
    const envFields = {
      "视角": getVal('env_view'),"环境": getVal('env_environment'),"场所": getVal('env_place'),
      "光效": getVal('env_detail'),"摄影参数": getVal('env_camera')
    };

    let md = "> 绘画提示词格式：\n> 关于女性：\n";
    for (const [k,v] of Object.entries(femaleFields)) md += `* ${k}：${v}\n`;
    md += "\n> 关于男性：\n";
    for (const [k,v] of Object.entries(maleFields)) md += `* ${k}：${v}\n`;
    md += "\n> 关于视角/环境/场景/摄影参数：\n";
    for (const [k,v] of Object.entries(envFields)) md += `* ${k}：${v}\n`;
    return md;
  }

  function updateDisplay() {
    document.getElementById('markdownDisplay').textContent = buildMarkdown();
  }

  function setStatus(msg, good = true) {
    const el = document.getElementById('statusMessage');
    el.textContent = msg;
    el.style.color = good ? '#b9d48b' : '#e08880';
    setTimeout(() => el.textContent = '', 2500);
  }

  // 复制
  async function copyText(text) {
    try {
      await navigator.clipboard.writeText(text);
      return true;
    } catch {
      const ta = document.createElement('textarea');
      ta.value = text;
      document.body.appendChild(ta);
      ta.select();
      document.execCommand('copy');
      document.body.removeChild(ta);
      return true;
    }
  }

  // 打开编辑弹窗
  function openEditModal(fieldId) {
    currentEditingField = fieldId;
    document.getElementById('modalFieldName').textContent = fieldId;
    const listDiv = document.getElementById('modalOptionsList');
    listDiv.innerHTML = '';
    const options = optionsData[fieldId] || [];
    options.forEach((opt, index) => {
      const row = document.createElement('div');
      row.className = 'option-row';
      const input = document.createElement('input');
      input.type = 'text';
      input.value = opt;
      input.setAttribute('data-index', index);
      const delBtn = document.createElement('button');
      delBtn.className = 'del-btn';
      delBtn.textContent = '删除';
      delBtn.onclick = () => {
        optionsData[fieldId].splice(index, 1);
        openEditModal(fieldId);
      };
      row.appendChild(input);
      row.appendChild(delBtn);
      listDiv.appendChild(row);
    });
    document.getElementById('editModal').classList.add('active');
  }

  function closeEditModal() {
    document.getElementById('editModal').classList.remove('active');
    currentEditingField = null;
  }

  function saveModalChanges() {
    if (!currentEditingField) return;
    const inputs = document.querySelectorAll('#modalOptionsList input');
    const newOptions = [];
    inputs.forEach(inp => {
      if (inp.value.trim()) newOptions.push(inp.value.trim());
    });
    if (newOptions.length === 0) {
      alert('至少需要一个选项！');
      return;
    }
    optionsData[currentEditingField] = newOptions;
    populateSelect(currentEditingField);
    updateDisplay();
    closeEditModal();
    setStatus('✅ 选项已更新');
  }

  function addOption() {
    if (!currentEditingField) return;
    optionsData[currentEditingField].push('新选项');
    openEditModal(currentEditingField);
  }

  // 初始化
  function init() {
    populateAllSelects();
    updateDisplay();

    // 生成按钮
    document.getElementById('generateBtn').addEventListener('click', () => {
      updateDisplay();
      setStatus('✅ Markdown已更新');
    });

    // 复制按钮
    document.getElementById('copyBtn').addEventListener('click', async () => {
      const md = buildMarkdown();
      const ok = await copyText(md);
      setStatus(ok ? '📋 已复制到剪贴板' : '❌ 复制失败', ok);
    });

    // 所有编辑按钮
    document.querySelectorAll('.edit-btn').forEach(btn => {
      btn.addEventListener('click', () => {
        const fieldId = btn.getAttribute('data-field');
        openEditModal(fieldId);
      });
    });

    // 弹窗按钮
    document.getElementById('saveModalBtn').addEventListener('click', saveModalChanges);
    document.getElementById('closeModalBtn').addEventListener('click', closeEditModal);
    document.getElementById('addOptionBtn').addEventListener('click', addOption);

    // 点击弹窗遮罩关闭
    document.getElementById('editModal').addEventListener('click', function(e) {
      if (e.target === this) closeEditModal();
    });

    // 下拉框变化时实时更新
    document.querySelectorAll('select').forEach(sel => {
      sel.addEventListener('change', updateDisplay);
    });
  }

  window.addEventListener('DOMContentLoaded', init);
})();
</script>
</body>
</html>
