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

There are all Magic Number:

1 - R . 2 - G . 3 - B . 4 - A

5 - RGB . 6 - RGBA . 7 - RG . 

11 - ShowPinName 


![image](https://github.com/AKaKLya/MatHelper/assets/67385510/8fbea380-58ce-433c-bc53-eb7cbb0ce31d)

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/df0f8480-3b42-4e5a-8e13-59599bfad32e)



But , the Number 11 is a Very Magic Number.

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/8d2d4c51-3c2f-4988-9bc7-607462ba9aaa)

Normal case:

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/272af20a-7ffd-414d-951e-2d26b2229c90)

Use Number 11: Select A Node , Enter Number 11 ,Click 'Add Mask Pin'

This Node Show its 'Channel Name'  -  'R'

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/ed28c442-b87c-491e-99ea-50b38d44ba28)

Hide its Channel Name:

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/f5f9d91b-5f3b-453e-a8bf-5fc309995b5e)

Click Again:

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/b1b02ed5-4133-4b53-b02e-6a85ba1d9977)

Names Back!

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/6769fc28-0152-4de7-94ee-74ba83f17abe)

## 2.4 Create Nodes
Human is lazy.

Now ,Follow ME!  Create A Node. Like this:

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/d0e630ab-130f-46c6-9633-4fdb8a4a3d9f)

Select this node.  Click 'TestNode1' Button

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/ef6711d3-4d89-4965-a093-9b6703ac2f7b)

God will give you Someeeeeeeeeee Nodes.

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/64d51491-0ce3-4434-bf33-8ce8581eee6b)

Even A Special Node: What is the fucking 'Lerp' ?

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/99bfd8f2-4af8-4bc1-b8f0-0736885a6f86)

OK, When you Use 'Add Mask Pin' to modify A Node , you can copy the Node code to Other Lazy Human,

He Copy Your Node To His Material , He can get the same Node as yours.

Eg: I have a UV Node,  and I use Magic Number to change it , I can give you the special changed Node.


What !?  Why ?  How ?

How can I give you these node ? 

Open Config Folder

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/a3f8c5fa-69e1-4d10-b356-c496e09301ad)

You can see the two file

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/f271b913-ca24-4b2f-bc2c-6e1280d404a5)

Folder 'AddNodeFile' have 2 Text File,  and the file saved MaterialNode Code.

When You  Click 'TestNode1' Button ,  I Copy a file content to Your Windows Cilipboard . And Paste in MaterialEditor.

So you get some nodes.

### Create Your Nodes

Follow Me. Create some nodes:

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/6190fc2d-e1f1-4187-80e2-636ad748e16e)

Select Them, and Ctrl+C Copy Code.

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/fa09e460-0259-4331-acb0-0e5e25296a64)

Open 'AddNodeFile' Folder

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/d63f3033-4fb7-4d4f-b3ea-18b4270222bd)

Create a File named '3.txt'

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/fe9b316c-866f-44ae-b731-1a2be87ae44b)

Paste MaterialNode Code to 3.txt , and save file.

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/522a698f-c4e6-4cf8-a266-745ded50bf34)

Open 'AddNodeFile.ini'

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/9a30946a-a541-487c-a950-bf6d4cdbe5fe)

You can see this:

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/c096a46a-252d-4c0c-b6a4-c3cf542611a7)

Change 'Num' to 3 , because 'AddNodeFile' Folder have 3 txt file.

in [name] , Add '3=YourNodeName'

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/0946ca6a-7c8c-4d8a-ac72-92a34b63edd9)

Save file .  Then back to UnrealEngine. Click 'Refresh Button'

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/91142d42-9971-4f94-8c0a-ccd325c24183)

Now , you can see 'YourNodesName'.

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/846f42d8-e074-4e19-b34e-8d24620ea12d)

Create A node.. Select it , and Click 'YourNodesName' Button

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/99da1073-0838-4531-b946-1b425ca3a744)

You can get what you saved nodes.

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/e2e92cde-eead-4489-9e14-15a69fd1ebf2)

What is that:

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/ff6404fe-c2a5-4af1-bdf5-8f7289b398b6)

just Relative Position, when paste nodes , node's position will Add this number.

You can see different position by Edit Offset Number.

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/b64dcd41-4bb2-4447-bb11-77e6993e8ca9)

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/72962a47-3a94-4119-9aa6-bde4859f970c)

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/c4e70a14-e326-4ddd-9719-a77ac15a5a17)


Select this Special node , and click 'YourNodesName'

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/f8578393-6c72-4d66-9cbc-57272598f57e)

RootoffsetX and RootoffsetY : 0

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/b4ca03d7-8238-4863-949d-96d1446406ed)

RootoffsetX and RootoffsetY : 100 , 800

![image](https://github.com/AKaKLya/MatHelper/assets/67385510/a62ba02a-5591-4769-9346-5b108a5e7131)



