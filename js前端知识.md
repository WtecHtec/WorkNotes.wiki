# 数组自定义排序 sort
arry.sory(callback)
callback: 可选(必须是函数)


function sortDataDiy(data,field) {

	return data.sort((string1,string2)=> {

         var a  = string2[field][0]

	     var b  =  string1[field][0]

	    if (a < b) {

	        return -1;

	    }

	    return 0;

	} )

 }

data: 对象数组

field: 指定排序属性

return -1 : 切换位置

return 0: 位置不变

