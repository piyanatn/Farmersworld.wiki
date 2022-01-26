

`function GetFWWPrice() {`
  `var url = "https://wax.alcor.exchange/api/markets/104";`
  `var response =UrlFetchApp.fetch(url);`
`//Logger.log(response.getContentText());`
 `var dataAll = JSON.parse(response.getContentText()); `
  `Logger.log(dataAll.last_price);`

 `var ss = SpreadsheetApp.getActiveSpreadsheet();`
 `var source_sheet = ss.getSheetByName("Sheet1");`
 `source_sheet.getRange("B4").setValue(dataAll.last_price);`

  `return dataAll.last_price;`
`}`


`function GetFWFPrice() {`
  `var url = "https://wax.alcor.exchange/api/markets/105";`
  `var response =UrlFetchApp.fetch(url);`
`//Logger.log(response.getContentText());`
 `var dataAll = JSON.parse(response.getContentText()); `
  `Logger.log(dataAll.last_price);`
 `var ss = SpreadsheetApp.getActiveSpreadsheet();`
 `var source_sheet = ss.getSheetByName("Sheet1");`
 `source_sheet.getRange("B5").setValue(dataAll.last_price);  `
  `return dataAll.last_price;`
`}`



`function GetFWGPrice() {`
  `var url = "https://wax.alcor.exchange/api/markets/106";`
  `var response =UrlFetchApp.fetch(url);`
`//Logger.log(response.getContentText());`
 `var dataAll = JSON.parse(response.getContentText()); `
  `Logger.log(dataAll.last_price);`
 `var ss = SpreadsheetApp.getActiveSpreadsheet();`
 `var source_sheet = ss.getSheetByName("Sheet1");`
 `source_sheet.getRange("B6").setValue(dataAll.last_price);    `
  `return dataAll.last_price;`
`}`
