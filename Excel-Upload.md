`<script src="../SiteAssets/xlsx.core.min.js" type="text/JavaScript"></script>`
`//Change event to dropdownlist`
`$('#file').change(handleFile);`

`function handleFile(e) {`
    `var files = e.target.files;`
    `var f=files[0];`
    `var reader = new FileReader();`
    `var name = f.name;`
    `var extention=name.substring(name.lastIndexOf(".")+1,name.length);`
    `if(extention!= "xlsx" && extention!= "xls" ){`
        `layer.alert("File not valid, please upload an excel file!", {						  `
          `title: 'Message'`
          `,btn: ['OK']`
          `,skin: 'layui-layer-molv' //样式类名`
        `});`
        `return false;`
    `}`

    `reader.onload = function (e) {`
        `var data = e.target.result;`
        `var result;`
        `var workbook = XLSX.read(data, { type: 'binary' });                `
        `var sheet_name_list = workbook.SheetNames;`
        `sheet_name_list.forEach(function (y) {`
            `var sheet=workbook.Sheets[y];`
            `if(sheet.A1.h!="Name" || sheet.B1.h!="Tel"  ){`
                `return false;`
            `}`
            `//Convert the cell value to Json`
            `var roa = XLSX.utils.sheet_to_json(workbook.Sheets[y]);`
            `if (roa.length > 0) {`
                `result = roa;`
            `}`
        `});`
        `//console.log(result);`
        `jsonData=result;`
        `renderTable(result);`
    `};`
    `reader.readAsArrayBuffer(f);`
`}`