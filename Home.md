# Welcome to the MatHelper wiki!
## 1.Initial 
### 1.1 Enable this plugin , You can find a button which named 'MatHelper'.

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/9483f378-9560-4b36-876b-d21c50e158b5)

### 1.2 Click button , it will open a window like this
 And you can Hide it to Sidebar , like this step:

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/0f275190-199a-4eb5-b611-6dd983fcef5f)

Drop it to The Right Area.

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/8dddac6f-0a24-47c9-971e-a1f4645f1522)


![image](https://github.com/AKaKLya/MatHelper/assets/67385510/f27d7a48-84a9-4764-adb6-7a5572050f38)

it will be like this, then you should Right Click the window title, 
Click the 'Dock to sidebar' button.

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/b97de847-a582-414d-812d-2e54b7d73c55)

OK!

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/2cae86a7-0b46-4ff2-94f5-bdd3e2c59b57)

Change the window Width:

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/69d69de6-6a31-47b8-8371-8b9d068c8fef)


## 2. How to use 
### 2.1 Set Group
In this case:

We want these nodes in the same Group that named 'Emissive'.

But, When you select there 3 Nodes , there is no Group Paramter , so what should we do ?

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/c1be451d-4931-4fa3-961d-5a7f9945ba3d)

Why ?  

TextureSampleParameter  and  ScalarParameter are diferent object class, 

All they have in common is the UMaterialExpression.

In fact ,we just Editing UMaterialExpressionParameter's Group Property , 

Editing  UMaterialExpressionTextureSampleParameter's  Group Property.

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/81040411-3f7a-430f-9102-8116f3211064)

Now, what we know ? 
1. Material's Paramter Node are diferent class.
2. These class all have a property named 'Group'.
3. If we can get selected nodes, then Edit their 'Group' property by diferent method.

Fortunately, MaterialEditor have a Function named 'GetSelectedNodes()'

So, I Made This Plugin to Edit These diferent 'Group'.


## 1.Select these Nodes, 

## 2.Enter 'Emissive' in the Textblock, 

## 3.Click 'Set Group'.

Tip: Do not forget Click Apply Button!

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/caa30ba4-a41b-4bba-9e2e-5a25b9cad86c)

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/f0b52372-cd86-4bfa-ade3-c410867ef4e5)

### Good! Ther are in the same Group !

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/b66a6df1-4a47-40b9-aa2b-e4707c093ae8)

### 2.2 Auto Group
Now We can Edit Any Node's Group Property.

But Human is lazy, how to Auto Edit Group Property ? 

There are some Nodes , and their Group name is none.

I want them be like this:

1.'Emissive Tex' and 'Emissive Multiply' should in the same Group named 'Emissive'

2.'Noise1 Tex ' and 'Noise Multiply' should in the same Group named 'Noise' 

3.'Ref Tex' and 'Ref' shold in the same Group named 'Ref'

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/ab3f67ef-a703-462d-890a-97354333f264)

### Remember this photo: there is no Group!

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/ec40f90e-4921-4673-90f5-99ac13eaa020)

Tip: We can get ParameterNode's name

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/11d1d9d2-0399-4501-b7bf-3e1fbffc75a0)

When we get a name - 'Emissive Tex' , Just find Key Words 'Emissive',  If it have the Key Words, We will Edit its Group named 'Emissive'
When we get a name - 'Noise1 Tex' , Just find Key Words 'Noise',  If it have the Key Words, We will Edit its Group named 'Noise'
When we get a name - 'Ref Tex' , Just find Key Words 'Ref',  If it have the Key Words, We will Edit its Group named 'Ref'

Click 'Open Config Folder' , and open 'AutoGroup.ini'

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/8e10e1d9-73a4-4378-b5f1-42a3c2085396)
![image](https://github.com/AKaKLya/MatHelper/assets/67385510/cf39169e-1a8f-4a60-8958-23ec49857013)

You can see some Key Words

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/08d8a028-fd12-4a0d-a671-f2f37b1bd37b)

If Node's Name Contain Any Key Words, the Node's Group will be Edit to The Key Words.

Now, Select All nodes that you want Auto Edit Group

Click 'Auto Group'  , And Apply !

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/9c9a8a1d-c201-4fe2-ad5a-eb8b03c6fceb)


![image](https://github.com/AKaKLya/MatHelper/assets/67385510/273dc010-87c1-463f-9b22-db43ab2a56c1)


![image](https://github.com/AKaKLya/MatHelper/assets/67385510/5c42d04c-7113-4a4e-b633-f18609ee86c7)
![image](https://github.com/AKaKLya/MatHelper/assets/67385510/7acea199-4ec5-475a-9868-867b0fd1f504)

Now , I want Control Opacity , so I Created a Node named 'Opacity Multiply', 

But , I want Auto Edit its Group.


![image](https://github.com/AKaKLya/MatHelper/assets/67385510/baf4fd69-8bd6-417b-a2e7-df954b812511)

Let's Edit 'AutoGroup.ini' , Add a Key Words named 'Opacity' , and Save File.

Click 'Open Config Folder' , Open 'AutoGroup.ini'.

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/407acc6c-9b87-462d-adca-30b3994e91fd)

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/9302d3a9-8eff-4bf0-92d2-b990ba3758e4)

 Add a Key Words named 'Opacity' , and Save File.

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/66b73e64-fcf1-4219-ae58-79436b7c5b95)

Back to Unreal Engine. 

Select Node ,Click 'Auto Group' 

Tip: Do not forget Apply !

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/1d3c3f45-ffb8-4ede-9d7a-c3bcba92b130)


![image](https://github.com/AKaKLya/MatHelper/assets/67385510/b0524a36-a39c-4838-8978-cab41dd6b368)

Good, 'Opacity Multiply' has its Group.

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/8830e012-6404-41ff-a698-26f304397a1b)

## 2.3 Add Mask Pin
Sometimes , I need a Mask Node to break channel.

But I am lazy . i do not want to create Mask Node.

So .....

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/1b2802c2-3b03-4930-a4a4-2f8baeab3529)

You know, when we use MaterialParameterCollection(MPC) , we must create a Mask Node. wtf ???

MPC give you a float4 data , and you just need float3 , you have to use Mask. What A Fucking Node!!!

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/be63ea80-1397-45a4-9c65-bf914416a21f)

Select a node , and enter Magic Number , click 'Add Mask Pin'

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/4cef6e33-33b2-4f7f-9dbf-6756e7813a97)

God will give you a mask!!

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/cc72c6d5-4581-4c3e-baaf-81eeb2efa3f5)



