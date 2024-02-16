# Welcome to the MatHelper wiki!
## 1.初始化
### 1.1 启用插件后，在Window工具栏下有一个'MatHelper'按钮

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/9483f378-9560-4b36-876b-d21c50e158b5)

### 1.2 点击'MatHelper'会出来一个窗口
可以把它隐藏到侧边栏：

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/0f275190-199a-4eb5-b611-6dd983fcef5f)

拖拽窗口附加到右侧区域

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/8dddac6f-0a24-47c9-971e-a1f4645f1522)


![image](https://github.com/AKaKLya/MatHelper/assets/67385510/f27d7a48-84a9-4764-adb6-7a5572050f38)

于是它会变成酱紫，右键点击'MatHelper'
再'Dock to sidebar'

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/b97de847-a582-414d-812d-2e54b7d73c55)

好了

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/2cae86a7-0b46-4ff2-94f5-bdd3e2c59b57)

还可以像酱紫调整窗口宽度

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/69d69de6-6a31-47b8-8371-8b9d068c8fef)


## 2. 如何使用
### 2.1 Set Group
我想修改这几个节点的组， 让它们都在'Emissive'组里，但是全选以后 左边面板根本没有Group

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/c1be451d-4931-4fa3-961d-5a7f9945ba3d)

焯！

贴图采样节点和数值节点是不同的Object类型

实际上，修改Group时， 改的是 UMaterialExpressionParameter 和 UMaterialExpressionTextureSampleParameter 的组


![image](https://github.com/AKaKLya/MatHelper/assets/67385510/81040411-3f7a-430f-9102-8116f3211064)

目前已知情况：
Now, what we know ? 
1. 材质参数节点有不同的类型
2. 这些类型都有一个叫做 Group 的属性
3. 如果能够获得选中的节点，然后分情况去设置组的话，就可以了

幸运的是，材质编辑器提供了一个方法'GetSelectedNodes()'

于是 就有了这个插件

## 1.选中节点

## 2.在文本框里输入'Emissive'

## 3.点击'Set Group'.

Tip: 别忘了 Apply !

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/caa30ba4-a41b-4bba-9e2e-5a25b9cad86c)

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/f0b52372-cd86-4bfa-ade3-c410867ef4e5)

### 好 ，现在它们在同一个组里了

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/b66a6df1-4a47-40b9-aa2b-e4707c093ae8)

### 2.2 Auto Group
现在已经可以修改节点的组了

但是 懒，我要它自动修改

下面的节点没有设组

但我想让它实现以下效果：

1.'Emissive Tex' 和 'Emissive Multiply'在 'Emissive' 组里

2.'Noise1 Tex ' 和 'Noise Multiply' 在 'Noise' 组里

3.'Ref Tex' 和 'Ref' 在 'Ref' 组里

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/ab3f67ef-a703-462d-890a-97354333f264)

### 记住现在的情况，它们没有组

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/ec40f90e-4921-4673-90f5-99ac13eaa020)

Tip: 可以获得参数节点的名称

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/11d1d9d2-0399-4501-b7bf-3e1fbffc75a0)

获得 'Emissive Tex' 名称时, 查找关键词 'Emissive',  如果找到的话 就把节点设为'Emissive'组

获得 'Noise1 Tex' 名称时, 查找关键词 'Noise',  如果找到的话 就把节点设为'Noise'组

获得 'Ref Tex' 名称时, 查找关键词 'Ref',  如果找到的话 就把节点设为'Ref'组

点击 'Open Config Folder' , 打开 'AutoGroup.ini'

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/8e10e1d9-73a4-4378-b5f1-42a3c2085396)
![image](https://github.com/AKaKLya/MatHelper/assets/67385510/cf39169e-1a8f-4a60-8958-23ec49857013)

你会看到一些关键词

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/08d8a028-fd12-4a0d-a671-f2f37b1bd37b)

如果节点名称包含任意一项'关键词'，那么这个节点的组会被设为'关键词'

选中你想要自动设组的节点

点击 'Auto Group'  , 然后 Apply !

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/9c9a8a1d-c201-4fe2-ad5a-eb8b03c6fceb)


![image](https://github.com/AKaKLya/MatHelper/assets/67385510/273dc010-87c1-463f-9b22-db43ab2a56c1)


![image](https://github.com/AKaKLya/MatHelper/assets/67385510/5c42d04c-7113-4a4e-b633-f18609ee86c7)
![image](https://github.com/AKaKLya/MatHelper/assets/67385510/7acea199-4ec5-475a-9868-867b0fd1f504)

现在，我想控制Opacity属性，于是创建了一个'Opacity Multiply'节点

但我要让它自动设组

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/baf4fd69-8bd6-417b-a2e7-df954b812511)

编辑'AutoGroup.ini'，添加关键词'Opacity'，保存文件

点击'Open Config Folder' , 打开'AutoGroup.ini'.

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/407acc6c-9b87-462d-adca-30b3994e91fd)

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/9302d3a9-8eff-4bf0-92d2-b990ba3758e4)

添加关键词'Opacity'，保存文件

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/66b73e64-fcf1-4219-ae58-79436b7c5b95)

回到引擎

选中节点 , 点击'Auto Group' 

Tip: 别忘了 Apply !

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/1d3c3f45-ffb8-4ede-9d7a-c3bcba92b130)


![image](https://github.com/AKaKLya/MatHelper/assets/67385510/b0524a36-a39c-4838-8978-cab41dd6b368)

好, 'Opacity Multiply' 有组了

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/8830e012-6404-41ff-a698-26f304397a1b)

## 2.3 Add Mask Pin
懒，不想创建 Mask 节点

于是.....

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/1b2802c2-3b03-4930-a4a4-2f8baeab3529)

使用材质参数集(MPC)时，必须用一个Mask节点， 焯

MPC只给一个Float4数据，但是我只需要Float3，那就不得不Mask一下

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/be63ea80-1397-45a4-9c65-bf914416a21f)

选中节点, 输入Magic数字 , 点击 'Add Mask Pin'

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/4cef6e33-33b2-4f7f-9dbf-6756e7813a97)

上帝赐予一个Mask

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/cc72c6d5-4581-4c3e-baaf-81eeb2efa3f5)

所有Magic数字

1 - R . 2 - G . 3 - B . 4 - A

5 - RGB . 6 - RGBA . 7 - RG . 

11 - ShowPinName 


![image](https://github.com/AKaKLya/MatHelper/assets/67385510/8fbea380-58ce-433c-bc53-eb7cbb0ce31d)

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/df0f8480-3b42-4e5a-8e13-59599bfad32e)

但是 数字11是非常Magic的

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/8d2d4c51-3c2f-4988-9bc7-607462ba9aaa)

正常情况：

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/272af20a-7ffd-414d-951e-2d26b2229c90)

使用数字 11: 选中节点 ,输入 11 ,点击'Add Mask Pin'

节点会显示通道的名称 - 'R'

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/ed28c442-b87c-491e-99ea-50b38d44ba28)

隐藏通道名称：

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/f5f9d91b-5f3b-453e-a8bf-5fc309995b5e)

再次点击：

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/b1b02ed5-4133-4b53-b02e-6a85ba1d9977)

显示通道名称：

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/6769fc28-0152-4de7-94ee-74ba83f17abe)

## 2.4 Create Nodes
懒.

跟我做，随便创建一个节点

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/d0e630ab-130f-46c6-9633-4fdb8a4a3d9f)

选中这个节点.  点'TestNode1' 按钮

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/ef6711d3-4d89-4965-a093-9b6703ac2f7b)

上帝赐予一些些些些些些些些些些些节点

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/64d51491-0ce3-4434-bf33-8ce8581eee6b)

甚至有一个不知道什么鬼的Lerp节点

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/99bfd8f2-4af8-4bc1-b8f0-0736885a6f86)

当你使用“Add Mask Pin”修改节点时，你可以将节点代码复制到其他人类，

他复制你的节点到他的材质，他可以得到和你一样的节点.

例如:我有一个UV节点，我用Magic Number来改变它，我可以给你改变后的节点。


What !?  Why ?  How ?

我是如何给你这些节点的 ? 

Open Config Folder

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/a3f8c5fa-69e1-4d10-b356-c496e09301ad)

你可以看到两个文件

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/f271b913-ca24-4b2f-bc2c-6e1280d404a5)

文件夹'AddNodeFile'里有2个 存放材质节点代码 的 Text文件

当你点击'TestNode1'按钮时， Text文件的内容会被复制到Windows系统的剪贴板里，然后在材质编辑器里面粘贴

于是你得到了这些节点

### 创建你自己的节点

跟我做，随便创建[一些]节点

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/6190fc2d-e1f1-4187-80e2-636ad748e16e)

选中它们，Ctrl+C 复制

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/fa09e460-0259-4331-acb0-0e5e25296a64)

打开'AddNodeFile' 文件夹

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/d63f3033-4fb7-4d4f-b3ea-18b4270222bd)

新建一个文件 叫做'3.txt'

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/fe9b316c-866f-44ae-b731-1a2be87ae44b)

把材质代码粘贴到 3.txt ，保存文件

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/522a698f-c4e6-4cf8-a266-745ded50bf34)

打开'AddNodeFile.ini'

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/9a30946a-a541-487c-a950-bf6d4cdbe5fe)

你可以看到以下内容：

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/c096a46a-252d-4c0c-b6a4-c3cf542611a7)

修改'Num' 为3 , 因为'AddNodeFile'文件夹里有3个Text文件

在[name]里 , 添加 '3=YourNodeName'

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/0946ca6a-7c8c-4d8a-ac72-92a34b63edd9)

保存文件 . 回到UE. 点击'Refresh Button'

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/91142d42-9971-4f94-8c0a-ccd325c24183)

你可以看到 'YourNodesName'.

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/846f42d8-e074-4e19-b34e-8d24620ea12d)

创建一个节点，并选中它，点击 'YourNodesName' 按钮

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/99da1073-0838-4531-b946-1b425ca3a744)

就会得到保存的节点

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/e2e92cde-eead-4489-9e14-15a69fd1ebf2)

这是什么？

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/ff6404fe-c2a5-4af1-bdf5-8f7289b398b6)

只是相对位置，当粘贴节点时，节点的位置会加上这个数字.

你可以通过编辑Offset看到不同的位置.

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/b64dcd41-4bb2-4447-bb11-77e6993e8ca9)

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/72962a47-3a94-4119-9aa6-bde4859f970c)

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/c4e70a14-e326-4ddd-9719-a77ac15a5a17)


选中这个特殊的节点,点击 'YourNodesName'

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/f8578393-6c72-4d66-9cbc-57272598f57e)

RootoffsetX and RootoffsetY : 0

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/b4ca03d7-8238-4863-949d-96d1446406ed)

RootoffsetX and RootoffsetY : 100 , 800

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/a62ba02a-5591-4769-9346-5b108a5e7131)



