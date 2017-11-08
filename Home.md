**FallenLeaf**

遊戲故事：

     小葉子今天終於要長大成人了，但是在落到地上前需要通過重重的關卡，在過程中需要一直補充能量
     不然在落地之前會枯掉而粉碎在空中。
遊戲名稱：

     落葉歸根
遊戲畫面：

![](https://raw.githubusercontent.com/LiuLucy/FallenLeaf/master/Assets/Image/%E8%83%8C%E6%99%AF.png)

系統需求:

     Android/IOS
流程與介面:

```flow
st=>start: Start :>https://amwiki.xf09.net[blank]
e=>end: End :>https://amwiki.xf09.net[blank]
op1=>operation: My Operation
op2=>operation: Stuff
sub1=>subroutine: My Subroutine
cond=>condition: Yes or No? :>https://amwiki.xf09.net[blank]
c2=>condition: Good idea
io=>inputoutput: catch something...

st->op1(right)->cond
cond(yes, right)->c2
cond(no)->sub1(left)->op1
c2(yes)->io->e
c2(no)->op2->e
```

場景地圖:

角色介紹:

系統設定:

裝備設定:

障礙物設定:

音樂曲目:
