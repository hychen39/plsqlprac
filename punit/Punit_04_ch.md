# PU Lesson 4 建立套件(Creating Packages)


## Practice 1: Create package exceptions

建立一套件，內有宣告自訂例外名稱並勾稽自訂錯誤代碼。該套件名稱為 `my_exceptions`. 內有兩個例外: `e_eat_too_much` 及 `e_work_too_much`，分別勾稽到錯誤代碼: -20000 及 -20010。此套件只宣告例外，所以不需要 package body (Bodiless Package)。

## Practice 2: Creating package procedures

建立一套件 `my_life`。套件中有兩個 public procedure: `eat()` 及 `work()`。執行 `eat()` 時拋出錯誤代碼 -20000。執行 `work()`時拋出錯誤代碼 -20010。錯誤訊息自訂.

## Practice 3: Calling package procedures and handling exceptions

寫一 anonymous block，依序呼叫 `my_life` 中的 `eat()` 及 `work()` 程序，並進行例外處理. 例外處理時, 以 Practice 1 的自訂例外名稱攔截例外, 印出錯誤訊息。`eat()` 及 `work()` 程序不能在例外處理區段中執行.

## Practice 4: Package Cursor

1. 建立一個 package specification `dept_pkg`.
2. 在 package spec 中自訂 `Record` 型態, 型態名稱自訂。  `Record` 型態包含 employee_id, first_name, last_name, dept_name 等 4 個欄位.
3. 在 package spec 中建立一個 Cursor, 名稱自訂, 回傳值為先前自訂的  `Record` 型態. 
   - 此 Cursor 的功能是查詢員工的 id, first name, last name, 及其所在的部門名稱 dept_name.
4. 建立 `dept_pkg` 的 package body， Body 中要實作 Cursor 的查詢.

5. 撰寫一匿名區塊, 使用此 package 提供的 Cursor, 印出員工的 id, first name, 及部門名稱(dept_name).

部分參考輸出如下:

```
...
105 David IT
106 Valli IT
107 Diana IT
108 Nancy Finance
109 Daniel Finance
110 John Finance
111 Ismael Finance
112 Jose Manuel Finance
113 Luis Finance
114 Den Purchasing
115 Alexander Purchasing
116 Shelli Purchasing
117 Sigal Purchasing
118 Guy Purchasing
119 Karen Purchasing
...
```

## Practice 5: Public and private prodedures/functions in package

在套件 `dept_pkg`  加入公開函數 `employee_count(p_department_id IN NUMBER) RETURN NUMBER`，回傳指定部門的員工人數。
若指定的部門不存在，則回傳 null. 

此函數會呼叫套件內的私有函數 `validate_department(p_department_id) RETURN BOOLEAN`，此私有函數會檢查指定的部門是否存在。若部門不存在會回傳 FALSE，若部門存在會回傳 TRUE。

使用 Select 敘述，製作報表顯示以下欄位:
- 部門編號 (department_id)
- 部門名稱 (department_name)
- 員工人數 (employee_count): 為 `employee_count` 函數



