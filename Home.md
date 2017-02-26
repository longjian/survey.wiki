## 调查问卷项目接口文档

>POST请求出错的返回结果
```sh
{
  success: 0,
  errorCode: 1,
  errorMsg: '信息不全'
}
```
>POST请求成功的返回结果
```sh
{
  success: 1
}
```
>获取问卷列表
>
>GET /survey/list
>
>返回当前问卷列表
>
```sh
{
    list: [
    {
	    sid:1001,			//问卷ID
	    title:"问卷标题1"
    },
    {
	    sid:1002,
	    title:"问卷标题2"
    },
    ....
}
```
>获取具体问卷信息
>
>GET /survey/{sid}/detail
>
>返回某个问卷信息
>
```sh
{
	title:"问卷标题"
	des:"问卷描述"
	info:"问卷属性信息"  //问卷其他属性，如被评价人姓名等
    list: [
    {
	    qid:1001,
	    type:1,					//是什么类型的题目（单选、多选、填空），具体定义如下：
	    						//  单选：0   多选：1   填空：2   评星：3   滑动：4；
	    typeData:[1,100], 		// 滑动题目需要额外数据确定选值的上下界
	    required:true			//是否必选
	    title:"问卷题目1",
	    option:["选项1","选项2","选项3","选项4"],		//根据数组长度显示相应数量的选项
    },
    {
	    qid:1002,
	    type:2,		
	    typeData:[1,100], 	
	    required:true	
	    title:"问卷题目1",
	    option:["选项1","选项2","选项3","选项4"],
    },
    ....
}
```     
