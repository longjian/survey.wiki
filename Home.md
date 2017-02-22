调查问卷项目接口文档

POST请求出错的返回结果
{
  success: 0,
  errorCode: 1,
  errorMsg: '信息不全'
}
POST请求成功的返回结果
{
  success: 1
}

获取问卷列表
GET /survey/list
返回当前问卷列表
{
    list: [
    {
	    sID:1001,			//问卷ID
	    title:"问卷标题1"
    },
    {
	    sID:1002,
	    title:"问卷标题2"
    },
    ....
}

获取具体问卷信息
GET /survey/detail/{id}
返回某个问卷信息
{
	title:"问卷标题"
	des:"问卷描述"
	info:"问卷属性信息"  //问卷其他属性，如被评价人姓名等
    list: [
    {
	    qID:1001,
	    type:1,					//是什么类型的题目（单选、多选、填空）
	    typeData:[1,100], 		//部分类型题目需要额外数据
	    required:true			//是否必选
	    title:"问卷题目1",
	    option:["选项1","选项2","选项3","选项4"],		//根据数组长度显示相应数量的选项
	    event:[0,14],			//触发事件，第一个表示选项一，第二个表示跳转到问题14
    },
    {
	    qID:1002,
	    type:2,		
	    typeData:[1,100], 	
	    required:true	
	    title:"问卷题目1",
	    option:["选项1","选项2","选项3","选项4"],
	    event:[0,4],
    },
    ....
}
          
