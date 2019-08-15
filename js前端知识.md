# 数组自定义排序 sort
arry.sory(callback)
callback: 可选(必须是函数)


function sortDataDiy(data,field,rev) {
	
	
	return data.sort((string1,string2)=> {
         var a  = string2[field][0]
         
	     var b  =  string1[field][0]
	    if (a < b) {
	        return -1 * rev;
	    }else if (a > b){
	    	return 1 * rev;
	    }
	    return 0;
   
	} )
	
}

data: 对象数组

field: 指定排序属性

rev: -1 升序, 1 降序

return -1 : 切换位置

return 0: 位置不变

