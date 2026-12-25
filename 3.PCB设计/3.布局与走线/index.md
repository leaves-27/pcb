# 目录
    1.PCB硬件设计讲解

    2.布局基本原则
    3.PCB布局与走线汇总

    4.DCDC关键管脚与布局布线
    5.天线、蓝牙、DCDC、NET布局走线讲解

    6.常见串行接口对比速查课件
    7.常见元器件国产厂家与国外可替换厂家对照

# PCB操作流程
    1.设置板子大小;
    2.设置原点位置;
    3.根据原理图从上到下摆放元件；
    4.走线前的准备工作：设置规则、图层隐藏；
    5.走线：走线-打孔-走线：topLayer用差分线，bottomLayer用单端线；常用打孔参数12/20；15/25
    6.铺铜：shift+S->tool->create region->xx;
    7.丝印：

## 设置板子大小    
    选中边框 -> D + Board shape -> defined from selected object;

## 设置原点位置
    E - > Origin - > Set;

## 根据原理图从上到下摆放元件
    1.排针要稍微往里放放，不要太靠边。否则会对板子有磨损
    2.晶振要靠近芯片
    3.先过电容，再过晶振
    4.天线的馈线要一条线
    5.包络最小

## 走线前的准备工作
    1.设置规则
    2.图层隐藏： 点击左下角矩形块，在弹出的弹框中隐藏元件符号（组件层对、机械层<除过机械1>）

### 删除走线
    先点击选中一段，然后按TAB   

### 设置规则
    1.Eletrical->Clearance->clearance
    2.Routing->Width->Width
    3.Routing->Routing Via Style -> RoutingVias
    4.Differential Pairs Routing -> USB2  
    5.Plane->Polygon Connect Style -> PolygonConnect
    6.Manufacturing->BoardOutineClearance
    7.PlaceMent->Component Clearance
    
#### Eletrical->Clearance->clearance
    间距: 8mil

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
    通孔焊盘链接
    SMD Pad Connection
    Via Connection:

#### Manufacturing->BoardOutineClearance
#### PlaceMent->Component Clearance

## 走线
### 打孔
## 打缝合孔
## 铺铜
## 丝印




