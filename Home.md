/**
 * 學生分組專題登記與查詢系統
 * Google Apps Script 後端程式
 */

// ==================== 系統設定 ====================
const SHEET_NAME = '專題資料表';
const SCRIPT_VERSION = '1.0.0';

/**
 * 初始化 Google Sheet 資料表結構
 * 第一次使用時執行此函數
 */
function initializeSheet() {
  const ss = SpreadsheetApp.getActiveSpreadsheet();
  
  // 檢查是否已存在專題資料表
  let sheet = ss.getSheetByName(SHEET_NAME);
  
  if (sheet) {
    const ui = SpreadsheetApp.getUi();
    const response = ui.alert(
      '確認初始化',
      '專題資料表已存在，是否要清空並重新初始化？\n（警告：此操作將刪除所有現有資料）',
      ui.ButtonSet.YES_NO
    );
    
    if (response == ui.Button.YES) {
      ss.deleteSheet(sheet);
    } else {
      ui.alert('已取消初始化作業');
      return;
    }
  }
  
  // 建立新的專題資料表
  sheet = ss.insertSheet(SHEET_NAME);
  
  // 設定標題列
  const headers = [
    '登記時間',
    '專題名稱',
    '功能說明',
    '成員1姓名',
    '成員1學號',
    '成員2姓名',
    '成員2學號',
    '成員3姓名',
    '成員3學號',
    '修改密碼',
    '最後修改時間'
  ];
  
  sheet.getRange(1, 1, 1, headers.length).setValues([headers]);
  
  // 設定標題列格式
  const headerRange = sheet.getRange(1, 1, 1, headers.length);
  headerRange.setBackground('#2C3E50')
             .setFontColor('#FFFFFF')
             .setFontWeight('bold')
             .setHorizontalAlignment('center');
  
  // 凍結標題列
  sheet.setFrozenRows(1);
  
  // 自動調整欄寬
  for (let i = 1; i <= headers.length; i++) {
    sheet.autoResizeColumn(i);
  }
  
  // 設定欄寬（某些欄位需要特別寬）
  sheet.setColumnWidth(2, 300);  // 專題名稱
  sheet.setColumnWidth(3, 400);  // 功能說明
  
  // 重要：將密碼欄位（第10欄）設定為純文字格式，避免純數字密碼被轉換成數字型態
  const lastRow = sheet.getMaxRows();
  sheet.getRange(2, 10, lastRow - 1, 1).setNumberFormat('@STRING@');
  
  SpreadsheetApp.getUi().alert('✅ 資料表初始化完成！');
  Logger.log('專題資料表初始化完成');
}

/**
 * 新增測試資料
 * 用於開發測試
 */
function addTestData() {
  const sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName(SHEET_NAME);
  
  if (!sheet) {
    SpreadsheetApp.getUi().alert('❌ 請先執行 initializeSheet() 初始化資料表');
    return;
  }
  
  const testData = [
    [
      new Date(),
      '智慧校園導覽系統',
      '開發一個基於 AR 技術的校園導覽 App，新生可透過手機掃描建築物即時顯示相關資訊，包含教室位置、歷史介紹、社團活動等。系統整合 Google Maps API 提供最佳路徑規劃。',
      '王小明',
      'A1234567',
      '李小華',
      'A1234568',
      '張小美',
      'A1234569',
      'test123',
      new Date()
    ],
    [
      new Date(),
      '線上選課輔助系統',
      '針對選課期間系統塞車問題，開發一個自動監控選課狀態的工具。可設定想選的課程清單，系統自動檢查餘額並在有名額時發送通知。提供課程評價、時間衝堂檢查等功能。',
      '陳大勇',
      'B2345678',
      '林小芳',
      'B2345679',
      '',
      '',
      'pass456',
      new Date()
    ],
    [
      new Date(),
      '永續校園資源回收追蹤平台',
      '建立校園資源回收數據視覺化平台，統計各系所、宿舍的回收成效。學生可透過掃描 QR Code 記錄回收行為累積環保點數，兌換校內商店優惠。希望提升師生環保意識。',
      '黃志明',
      'C3456789',
      '吳佩珊',
      'C3456790',
      '劉建國',
      'C3456791',
      'eco2024',
      new Date()
    ]
  ];
  
  // 從第二列開始寫入（第一列是標題）
  const startRow = sheet.getLastRow() + 1;
  sheet.getRange(startRow, 1, testData.length, testData[0].length).setValues(testData);
  
  // 設定日期格式
  sheet.getRange(startRow, 1, testData.length, 1).setNumberFormat('yyyy-mm-dd hh:mm:ss');
  sheet.getRange(startRow, 11, testData.length, 1).setNumberFormat('yyyy-mm-dd hh:mm:ss');
  
  // 重要：將密碼欄位設定為純文字格式並重新寫入每個密碼
  const passwordRange = sheet.getRange(startRow, 10, testData.length, 1);
  passwordRange.setNumberFormat('@STRING@');
  
  // 重新寫入密碼確保是字串格式
  const passwords = testData.map(row => [String(row[9])]);  // row[9] 是密碼欄位
  passwordRange.setValues(passwords);
  
  SpreadsheetApp.getUi().alert(`✅ 已新增 ${testData.length} 筆測試資料`);
  Logger.log(`新增 ${testData.length} 筆測試資料`);
}

/**
 * 取得所有專題列表（不含密碼）
 */
function getProjectList() {
  try {
    const sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName(SHEET_NAME);
    
    if (!sheet) {
      return { success: false, message: '資料表不存在，請先初始化' };
    }
    
    const lastRow = sheet.getLastRow();
    
    if (lastRow < 2) {
      return { success: true, data: [] };
    }
    
    // 取得所有資料（除了標題列）
    const data = sheet.getRange(2, 1, lastRow - 1, 11).getValues();
    
    // 轉換為 JSON 格式，不包含密碼
    const projects = data.map((row, index) => ({
      id: index + 2, // 實際列數（從2開始）
      registerTime: Utilities.formatDate(new Date(row[0]), Session.getScriptTimeZone(), 'yyyy-MM-dd HH:mm'),
      projectName: row[1],
      description: row[2],
      members: [
        { name: row[3], studentId: row[4] },
        row[5] ? { name: row[5], studentId: row[6] } : null,
        row[7] ? { name: row[7], studentId: row[8] } : null
      ].filter(m => m !== null),
      lastModified: row[10] ? Utilities.formatDate(new Date(row[10]), Session.getScriptTimeZone(), 'yyyy-MM-dd HH:mm') : ''
    }));
    
    return { success: true, data: projects };
    
  } catch (error) {
    Logger.log('getProjectList 錯誤: ' + error.toString());
    return { success: false, message: '取得資料時發生錯誤：' + error.toString() };
  }
}

/**
 * 新增專題
 */
function addProject(formData) {
  try {
    const sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName(SHEET_NAME);
    
    if (!sheet) {
      return { success: false, message: '資料表不存在，請先初始化' };
    }
    
    // 驗證必填欄位
    if (!formData.projectName || !formData.description || !formData.password) {
      return { success: false, message: '請填寫所有必填欄位' };
    }
    
    if (!formData.members || formData.members.length < 2 || formData.members.length > 3) {
      return { success: false, message: '成員數量必須為 2-3 位' };
    }
    
    // 驗證字數限制
    if (formData.projectName.length > 50) {
      return { success: false, message: '專題名稱不可超過 50 字' };
    }
    
    if (formData.description.length > 500) {
      return { success: false, message: '功能說明不可超過 500 字' };
    }
    
    // 準備寫入的資料
    const now = new Date();
    const rowData = [
      now,                                          // 登記時間
      formData.projectName,                         // 專題名稱
      formData.description,                         // 功能說明
      formData.members[0].name,                     // 成員1姓名
      formData.members[0].studentId,                // 成員1學號
      formData.members[1]?.name || '',              // 成員2姓名
      formData.members[1]?.studentId || '',         // 成員2學號
      formData.members[2]?.name || '',              // 成員3姓名
      formData.members[2]?.studentId || '',         // 成員3學號
      formData.password,                            // 修改密碼
      now                                           // 最後修改時間
    ];
    
    // 寫入資料
    const newRow = sheet.getLastRow() + 1;
    sheet.getRange(newRow, 1, 1, rowData.length).setValues([rowData]);
    
    // 設定日期格式
    sheet.getRange(newRow, 1).setNumberFormat('yyyy-mm-dd hh:mm:ss');
    sheet.getRange(newRow, 11).setNumberFormat('yyyy-mm-dd hh:mm:ss');
    
    // 重要：將密碼欄位設定為純文字格式並重新寫入
    // 因為 setValues 時 Google Sheets 可能已經把純數字轉成數字型態
    // 所以需要先設定格式，再用 setValue 重新寫入確保是字串
    const passwordCell = sheet.getRange(newRow, 10);
    passwordCell.setNumberFormat('@STRING@');
    passwordCell.setValue(String(formData.password));  // 強制轉成字串重新寫入
    
    return { 
      success: true, 
      message: '✅ 專題登記成功！',
      projectId: newRow
    };
    
  } catch (error) {
    Logger.log('addProject 錯誤: ' + error.toString());
    return { success: false, message: '新增專題時發生錯誤：' + error.toString() };
  }
}

/**
 * 驗證修改密碼
 */
function verifyPassword(projectId, password) {
  try {
    const sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName(SHEET_NAME);
    
    if (!sheet) {
      return { success: false, message: '資料表不存在' };
    }
    
    // 取得該專題的密碼
    const storedPassword = sheet.getRange(projectId, 10).getValue();
    
    // 重要：將兩個密碼都轉換成字串再比對（解決數字型態問題）
    const storedPasswordStr = String(storedPassword);
    const inputPasswordStr = String(password);
    
    if (storedPasswordStr === inputPasswordStr) {
      // 密碼正確，回傳完整資料
      const rowData = sheet.getRange(projectId, 1, 1, 11).getValues()[0];
      
      return {
        success: true,
        data: {
          projectName: rowData[1],
          description: rowData[2],
          members: [
            { name: rowData[3], studentId: rowData[4] },
            rowData[5] ? { name: rowData[5], studentId: rowData[6] } : null,
            rowData[7] ? { name: rowData[7], studentId: rowData[8] } : null
          ].filter(m => m !== null)
        }
      };
    } else {
      return { success: false, message: '❌ 密碼錯誤' };
    }
    
  } catch (error) {
    Logger.log('verifyPassword 錯誤: ' + error.toString());
    return { success: false, message: '驗證時發生錯誤：' + error.toString() };
  }
}

/**
 * 更新專題資料
 */
function updateProject(projectId, formData, password) {
  try {
    const sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName(SHEET_NAME);
    
    if (!sheet) {
      return { success: false, message: '資料表不存在' };
    }
    
    // 先驗證密碼
    const storedPassword = sheet.getRange(projectId, 10).getValue();
    
    // 重要：將兩個密碼都轉換成字串再比對（解決數字型態問題）
    const storedPasswordStr = String(storedPassword);
    const inputPasswordStr = String(password);
    
    if (storedPasswordStr !== inputPasswordStr) {
      return { success: false, message: '❌ 密碼錯誤' };
    }
    
    // 驗證資料
    if (!formData.projectName || !formData.description) {
      return { success: false, message: '請填寫所有必填欄位' };
    }
    
    if (!formData.members || formData.members.length < 2 || formData.members.length > 3) {
      return { success: false, message: '成員數量必須為 2-3 位' };
    }
    
    if (formData.projectName.length > 50) {
      return { success: false, message: '專題名稱不可超過 50 字' };
    }
    
    if (formData.description.length > 500) {
      return { success: false, message: '功能說明不可超過 500 字' };
    }
    
    // 更新資料（不更新登記時間和密碼）
    sheet.getRange(projectId, 2).setValue(formData.projectName);
    sheet.getRange(projectId, 3).setValue(formData.description);
    sheet.getRange(projectId, 4).setValue(formData.members[0].name);
    sheet.getRange(projectId, 5).setValue(formData.members[0].studentId);
    sheet.getRange(projectId, 6).setValue(formData.members[1]?.name || '');
    sheet.getRange(projectId, 7).setValue(formData.members[1]?.studentId || '');
    sheet.getRange(projectId, 8).setValue(formData.members[2]?.name || '');
    sheet.getRange(projectId, 9).setValue(formData.members[2]?.studentId || '');
    
    // 更新最後修改時間
    const now = new Date();
    sheet.getRange(projectId, 11).setValue(now);
    sheet.getRange(projectId, 11).setNumberFormat('yyyy-mm-dd hh:mm:ss');
    
    return { 
      success: true, 
      message: '✅ 專題資料更新成功！'
    };
    
  } catch (error) {
    Logger.log('updateProject 錯誤: ' + error.toString());
    return { success: false, message: '更新專題時發生錯誤：' + error.toString() };
  }
}

/**
 * 修正現有專題的密碼格式
 * 手動執行此函數來修正已存在的純數字密碼問題
 * 使用時機：當發現舊的專題密碼驗證有問題時
 */
function fixExistingPasswords() {
  try {
    const sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName(SHEET_NAME);
    
    if (!sheet) {
      SpreadsheetApp.getUi().alert('❌ 資料表不存在，請先執行 initializeSheet()');
      return;
    }
    
    const lastRow = sheet.getLastRow();
    
    if (lastRow < 2) {
      SpreadsheetApp.getUi().alert('ℹ️ 沒有資料需要修正');
      return;
    }
    
    // 取得所有密碼欄位的資料
    const passwords = sheet.getRange(2, 10, lastRow - 1, 1).getValues();
    
    // 轉換成字串並重新寫入
    const fixedPasswords = passwords.map(row => [String(row[0])]);
    sheet.getRange(2, 10, lastRow - 1, 1).setValues(fixedPasswords);
    
    // 設定為純文字格式
    sheet.getRange(2, 10, lastRow - 1, 1).setNumberFormat('@STRING@');
    
    SpreadsheetApp.getUi().alert(`✅ 已修正 ${lastRow - 1} 筆專題的密碼格式`);
    Logger.log(`修正 ${lastRow - 1} 筆專題的密碼格式`);
    
  } catch (error) {
    Logger.log('fixExistingPasswords 錯誤: ' + error.toString());
    SpreadsheetApp.getUi().alert('❌ 修正時發生錯誤：' + error.toString());
  }
}

/**
 * Web App 主要進入點
 */
function doGet(e) {
  return HtmlService.createHtmlOutputFromFile('index')
    .setTitle('學生分組專題登記與查詢系統')
    .setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL);
}
