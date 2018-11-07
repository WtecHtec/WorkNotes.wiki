### 1、 安装相关依赖

### 主要是两个依赖

npm install --save xlsx file-saver 

### 、组件里头引入

    import FileSaver from 'file-saver'
    import XLSX from 'xlsx'

### 组件methods里写一个方法

export2Excel() {
　　　　　　require.ensure([], () => {
　　　　　　　
　const { export_json_to_excel } = require('../../vendor/Export2Excel');

　　　　　　　　const tHeader = ['序号', 'IMSI', 'MSISDN', '证件号码', '姓名']; //对应表格输出的title

　　　　　　　　const filterVal = ['ID', 'imsi', 'msisdn', 'address', 'name']; // 对应表格输出的数据

　　　　　　　　const list = this.tableData;

　　　　　　　　const data = this.formatJson(filterVal, list);

　　　　　　　　export_json_to_excel(tHeader, data, '列表excel'); //对应下载文件的名字

　　　　　　})

　　　　},

　　　　formatJson(filterVal, jsonData) {

　　　　　　return jsonData.map(v => filterVal.map(j => v[j]))

　　　　}


### 　四、按钮导出调用export2Excel方法

### 　

### 　　　　　注：如果webpack报解析错误：

　　　　　　在build----webpack.base.conf.js中resolve的alias加入 'vendor': path.resolve(__dirname, '../src/vendor'),
　　　　　　即可解决