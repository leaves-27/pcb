# 目录
    1.PCB硬件设计讲解

    2.布局基本原则
    3.PCB布局与走线汇总

    4.DCDC关键管脚与布局布线
    5.天线、蓝牙、DCDC、NET布局走线讲解

    6.常见串行接口对比速查课件
    7.常见元器件国产厂家与国外可替换厂家对照

# PCB操作流程
    1.打开工程文件；
    2.导入已有文档和库；
    3.设置板子大小;
    4.设置原点位置;
    5.导入原理图;

    6.根据原理图从上到下摆放元件；
    7.走线前的准备工作：设置规则、图层隐藏；
    8.走线：走线-打孔-走线：topLayer用差分线，bottomLayer用单端线；常用打孔参数12/20；15/25
    9.铺铜：shift+S->tool->create region->xx;
    10.丝印：

## 设置板子大小    
    选中边框 -> D + Board shape -> defined from selected object;

## 设置原点位置
    E - > Origin - > Set;

## 导入原理图
    1.Design -> import change from xx -> 在弹出的弹框中选中相关项->点击验证变更按钮 -> 点击执行变更按钮；
    2.删除room;

## 摆件
    总的思路：根据原理图从上到下摆放元件。另外要注意的一些规则：
    1.排针要稍微往里放放，不要太靠边。否则会对板子有磨损
    2.晶振要靠近芯片
    3.先过电容，再过晶振
    4.天线的馈线要一条线
    5.包络最小
    6.电源等好几安的要放大铜块所以在摆放的时候，上下间距要留有余量；小电流的模拟信号等紧凑型布局。

## 走线前的准备工作
    1.图层隐藏： 点击左下角矩形块，在弹出的弹框中隐藏元件（组件层、机械层<除过机械1>）
    2.设置规则

### 删除走线
    先点击选中一段，然后按TAB   

### 设置规则
    打开设置规则面板：design-> rules 
    具体设置项：
    1.间距：Eletrical->Clearance->clearance
    2.线宽：Routing->Width->Width
    3.Routing->Routing Via Style -> RoutingVias
    4.差分对线宽/间距： Differential Pairs Routing -> USB2  
    5.铜的链接方式：Plane->Polygon Connect Style -> PolygonConnect（通孔焊盘链接、贴片焊盘链接）
    6.走线距离板边的最小间距：Manufacturing->BoardOutineClearance
    7.元件间距：PlaceMent->Component Clearance

#### Eletrical->Clearance->clearance
    最小间距: 8mil
    勾选忽略焊盘间距

#### Routing->Width->Width
    线宽: 最小3mil,最大200mil,首选10mil 

#### Routing->Routing Via Style -> RoutingVias
    孔径内径：最小、最大、优先
    过孔外径：最小、最大、优先

#### Differential Pairs Routing -> USB2
    最小宽度：8
    最小间隙：10
    最大宽度：8
    最大间隙：10
    优选宽度：8
    优先间隙：10

#### Plane->Polygon Connect Style -> PolygonConnect    
    在高级下设置：
    1.通孔焊盘链接: 第一个
    2.SMD Pad Connection: 
    3.Via Connection: 第二个

#### Manufacturing->BoardOutineClearance
    选中当前目录->新建规则
    有企业标准按标准，没有默认15

#### PlaceMent->Component Clearance
    最小水平间距改为0;

## 走线
    两层板：信号在左侧、电源在右侧。
    线宽调整为20mil；

### 打孔
    点击过孔
    在页面上点击
    双击过孔
    设置过孔孔径和焊盘：12/20-15/25;
    盖油：solder->trend
    剪贴：ctrl+X
    粘贴：ctrl+v

### 线重叠的时候的注意事项
    尽量十字交叉，不要倾斜。因为十字交叉重叠最小

## 铺铜
    1.显示单层模式：shift +s;
    2.显示铺铜面板：见如下。
    3.更改参数并铺铜(先铺底层，铺的时候点击repour)。
    4.点击空白；
    5.重复2、3步骤。

### 显示单层模式:
    单层模式有三种状态：
    1.常规多图层视图
    2.单层模式(灰暗其他层)：
    3.单层模式(完全隐藏其他层) 

### 显示铺铜面板
    1.切换到板框所在的机械1图层，并选中板框；  
    2.选择菜单Tools->Convert->第一个Create；
    3.双击板子中间；    

### 更改参数
    1.名称：更改为GND
    2.图层：更改为TopLayer
    3.0.1
    4.11
    5.第二个
    6.打勾

## 打孔
    1.打孔：design -> via -> add
    2.盖油：

### 孔径设置
    15/25
    GND

### 盖油
    选中某个孔->右键->查找相似对象->在打开的属性面板对盖油的参数进行打钩

## DRC
    1.Tools
    2.design rule check
    3.Rules To Check下的Electrical和Routing全部打钩，其他全部不打钩。
    4.运行DRC

## 丝印
    1.切换到丝印图层：点击Top overlay;
    2.隐藏其他图层：shift +s;
    3.调整字体参数：查找相似对象；
    4.调整丝印方向和位置：拖动；
    5.检查丝印有没有压到焊盘。

### 调整字体参数
    1.选中某个丝印；
    2.右键查找相似对象；
    3.在属性面板调整字体相关属性；

#### 查找相似对象时的参数设置
    1.位号选相似的
    2.顶层丝印图层选相似

#### 需要修改的相关属性
    修改参数的目的是为了保证丝印的清晰度，其要和板厂确定。一般常规是如下这样的：
    1.描边宽度/轮廓线宽度：Stroke Width设置为6mil。
    2.文本高度：Text Height设置为45mil()
    3.字体类型：选Sans Serif
    4.字体位置：autoposition 选center

#### 调整丝印方向和位置
    1.方向只能有两个方向；
    2.位置不能放在焊盘上面；

## 天线
    两面挖铜，正面不阻焊


# 手动打孔
    1.选中via，在页面空白处点击
    2.选中->右键->相似对象->更改
    3.Ctrl+X、CTtl+V
    4.点击

## 注意事项
    两层板附近多打几个孔，方便尽快回流，以避免共面波导。    
   

# 快捷键    
    切换单位：Q;
    切换单层模式: Shit + s;
    旋转：鼠标左键按着 + 空格；
    看3D视图: 鼠标右键拖动;
    看元件3D : Shift + z;
    镜像：X\Y;
    走线的全部选中：先选中一小段，然后按Tab
    高亮显示地：切到Top Solder,Ctrl + 鼠标左键点击
    让元件高亮：shift + 鼠标悬浮;ctrl + 鼠标左键点击










