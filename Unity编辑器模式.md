https://author.baidu.com/home/1552398332532136  
http://www.xuanyusong.com/archives/2202  
https://blog.csdn.net/qq_33337811/article/details/61920340  

# Attributes属性    
Attributes属性：  
属于U3D的RunTimeClass，所以要加上命名空间：   
using UnityEngine;   
using System.Collections;  

1.AddComponentMenu   
将一个脚本添加到 Component 菜单中，然后你便可以通过 Component ->（你设置的名字）为一个选中的游戏对象创建该脚本  
[AddComponentMenu("Learning/People")]  

2.RequireComponent()   
自动帮你添加你需要的组件，如果已经存在则不再重复添加，且不能移除  
[RequireComponent(typeof(Rigidbody))]  

3.1.ContextMenu()  
针对方法，ContextMenu（）属性允许添加一个命令到该组件上，你可以通过右键或者点击设置图标来调用到它（一般用于函数），且是在非运行状态下执行该函数;   
[ContextMenu("OutputInfo")]  

3.2.ContextMenuItem()   
针对字段，属性允许添加一个命令到该变量上，可通过右击变量来调用对应方法  
[ContextMenuItem（"OutputInfo"）]  

4.HelpURL()   
提供一个自定义的文档链接，点击组件上的文档图标既能打开到你指定的链接  
[HelpURL("http://www.baidu.com")]  

5.InitializeOnLoad 启动事件监听   
在启动Unity的时候运行编辑器脚本  
[InitializeOnLoad]  

将部分代码仅在Unity编辑模式下执行  
#if UNITY_EDITOR  
    //Code......  
#endif  



# Editor，生命周期函数  
Editor.OnSceneGUI()  
在编辑模式下，在XXX时机更新  

  
# MonoBehaviour，生命周期函数  
MonoBehaviour.OnDrawGizmos()  
在任何状态（编辑&游戏模式）每帧调用，用来更新全部游戏物体的Gizmos相关逻辑  
MonoBehaviour.OnDrawGizmosSelected()  
在任何状态（编辑&游戏模式）每帧调用，用来更新所选中游戏物体的Gizmos相关逻辑  

Gizmos.color = Color.white; //设置绘制颜色  
Gizmos.DrawLine() //设置绘制线  