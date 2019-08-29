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

# 树数据，找到某个值所在的索引数组

traverseDevPath(obj, target, all, parentId, arr) {

    let self = this

      for (let i = 0; i < obj.length; i++) {

        if (parentId) {

          if (obj[i].id === parentId) {

            arr.push(i)

            parentId = obj[i].parentId

            if (obj[i].parentId === '0') {

              arr.push(0)

              return

            }

            self.traverseDevPath(all, target, all, parentId, arr)

          } else {

            if (obj[i].children && obj[i].children.length > 0) {

              self.traverseDevPath(obj[i].children, target, all, parentId, arr)

            }

          }

        } else {

          if (obj[i].id === target) {

            arr.push(i)

            parentId = obj[i].parentId

            if (obj[i].parentId === '0') {

              arr.push(0)

              return

            }

            self.traverseDevPath(all, target, all, parentId, arr)

          } 

          if (obj[i].children && obj[i].children.length > 0) {

            self.traverseDevPath(obj[i].children, target, all, null, arr)

          }

        }  
  
    }

  }

obj： 数据数组
target： 目标数据
all： 数据数组
parentId： 父级id
arr： 返回索引数组


# ref 与 $ref

  ref 在 Vue 中是用来给元素或是子组件注册引用信息到父组件或是 Vue 实例上，注册后的引用信息都会呈现在父组件/Vue 实例的 $.refs 上
  
  如: 

    <el-input ref='input' />

  过 $.refs 获取到引用的 DOM 对象或是子组件信息及方法

  如:

    let  elinput =  this.$refs.input.value