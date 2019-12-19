https://segmentfault.com/a/1190000014242385
# Import
````
<script src="../SiteAssets/xlsx.core.min.js" type="text/JavaScript"></script>
//Change event to dropdownlist
$('#file').change(handleFile);

function handleFile(e) {
    var files = e.target.files;
    var f=files[0];
    var reader = new FileReader();
    var name = f.name;
    var extention=name.substring(name.lastIndexOf(".")+1,name.length);
    if(extention!= "xlsx" && extention!= "xls" ){
        layer.alert("File not valid, please upload an excel file!", {						  
          title: 'Message'
          ,btn: ['OK']
          ,skin: 'layui-layer-molv' //样式类名
        });
        return false;
    }

    reader.onload = function (e) {
        var data = e.target.result;
        var result;
        var workbook = XLSX.read(data, { type: 'binary' });                
        var sheet_name_list = workbook.SheetNames;
        sheet_name_list.forEach(function (y) {
            var sheet=workbook.Sheets[y];
            if(sheet.A1.h!="Name" || sheet.B1.h!="Tel"  ){
                return false;
            }
            //Convert the cell value to Json
            var roa = XLSX.utils.sheet_to_json(workbook.Sheets[y]);
            if (roa.length > 0) {
                result = roa;
            }
        });
        //console.log(result);
        jsonData=result;
        renderTable(result);
    };
    reader.readAsArrayBuffer(f);
}
````
# Export
````
var wopts = {
        bookType: 'xlsx',
        bookSST: false, 
        type: 'binary'
    };
var workBook = {
        SheetNames: ['Sheet1'],
        Sheets: {},
        Props: {}
    };
    
function json2Excel() {

    //1、XLSX.utils.json_to_sheet(data) 接收一个对象数组并返回一个基于对象关键字自动生成的“标题”的工作表，默认的列顺序由使用Object.keys的字段的第一次出现确定
    //2、将数据放入对象workBook的Sheets中等待输出
    workBook.Sheets['Sheet1'] = XLSX.utils.json_to_sheet(dataSource)
    
    //3、XLSX.write() 开始编写Excel表格
    //4、changeData() 将数据处理成需要输出的格式
    saveAs(new Blob([changeData(XLSX.write(workBook, wopts))], {type: 'application/octet-stream'}))
}
````