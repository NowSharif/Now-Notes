# ServiceNow UI Pages: Complete Practice Guide – Beginner to Advanced

**A comprehensive, hands-on guide for mastering ServiceNow UI Page development through progressive examples. Each example includes complete code for HTML, Client Script, and Processing Script sections.**

---

## Table of Contents

1. [Introduction to ServiceNow UI Pages](#introduction)
2. [Beginner Level Examples](#beginner-examples)
3. [Intermediate Level Examples](#intermediate-examples)
4. [Advanced Level Examples](#advanced-examples)
5. [Jelly Scripting Reference](#jelly-reference)
6. [Best Practices](#best-practices)
7. [Resources and References](#resources)

---

<a name="introduction"></a>
## 1. Introduction to ServiceNow UI Pages

### What are UI Pages?

UI Pages are custom web pages within ServiceNow that allow developers to create tailored user interfaces using Jelly (XML-based scripting language), HTML, JavaScript, and server-side code. UI Pages enable you to build forms, dashboards, modal dialogs, wizards, and other custom interfaces that integrate seamlessly with ServiceNow data and APIs.

**Reference:** ServiceNow Documentation - UI Pages[36]

### Components of a UI Page

Every UI Page consists of three main sections:

1. **HTML field**: Contains Jelly script and HTML markup that defines the page structure and layout
2. **Client Script field**: JavaScript code that runs in the browser for client-side behavior
3. **Processing Script field**: Server-side JavaScript executed when the form is submitted

**Reference:** ServiceNow Community - UI Page Components[111]

### How to Create and Access UI Pages

**Creating a UI Page:**
1. Navigate to **System UI > UI Pages**
2. Click **New**
3. Fill in the required fields (Name, Category)
4. Add your code to HTML, Client Script, and Processing Script sections
5. Click **Submit**

**Accessing a UI Page:**
```
https://<instance>.service-now.com/<page_name>.do
```

Or with parameters:
```
https://<instance>.service-now.com/<page_name>.do?sysparm_param1=value1
```

**Reference:** ServiceNow Documentation - Creating Custom UI Pages[135]

### When to Use UI Pages

- Custom forms that don't fit standard form layouts
- Modal dialogs and popup windows
- Dashboard widgets
- Multi-step wizards
- Custom data entry interfaces
- Integration interfaces for external systems

---

<a name="beginner-examples"></a>
## 2. Beginner Level Examples

### Example 1: Hello World UI Page

**Objective:** Display a simple text message using Jelly

**UI Page Name:** `hello_world_demo`

**HTML:**
```xml
<?xml version="1.0" encoding="utf-8"?>
<j:jelly trim="false" xmlns:j="jelly:core" xmlns:g="glide">
  <h1 style="font-family: Arial; color: #0072C6; text-align: center;">
    Hello, World from ServiceNow UI Page!
  </h1>
  <p style="text-align: center;">
    This is your first custom UI Page.
  </p>
</j:jelly>
```

**Client Script:**
```javascript
// No client script needed for static display
```

**Processing Script:**
```javascript
// No processing script needed for static display
```

**How to Test:**
Navigate to: `https://<instance>.service-now.com/hello_world_demo.do`

**Reference:** ServiceNow Community - Introduction to Jelly Script[2]

---

### Example 2: Simple Form with Input and Display

**Objective:** Create a form that accepts user input and displays a greeting

**UI Page Name:** `greeting_form`

**HTML:**
```xml
<?xml version="1.0" encoding="utf-8"?>
<j:jelly trim="false" xmlns:j="jelly:core" xmlns:g="glide">
  <style>
    .form-container {
      max-width: 500px;
      margin: 50px auto;
      padding: 20px;
      border: 1px solid #ccc;
      border-radius: 5px;
    }
    .form-group {
      margin-bottom: 15px;
    }
    .form-group label {
      display: block;
      margin-bottom: 5px;
      font-weight: bold;
    }
    .form-group input[type="text"] {
      width: 100%;
      padding: 8px;
      border: 1px solid #ddd;
      border-radius: 3px;
    }
    .btn-submit {
      background-color: #0072C6;
      color: white;
      padding: 10px 20px;
      border: none;
      border-radius: 3px;
      cursor: pointer;
    }
    .success-message {
      margin-top: 20px;
      padding: 15px;
      background-color: #d4edda;
      border: 1px solid #c3e6cb;
      border-radius: 3px;
      color: #155724;
    }
  </style>
  
  <div class="form-container">
    <h2>Greeting Form</h2>
    <form method="post">
      <div class="form-group">
        <label for="userName">Enter Your Name:</label>
        <input type="text" name="userName" id="userName" required="required"/>
      </div>
      <div class="form-group">
        <input type="submit" value="Submit" class="btn-submit"/>
      </div>
    </form>
    
    <j:if test="${!empty(param.userName)}">
      <div class="success-message">
        <strong>Hello, ${param.userName}!</strong>
        <br/>
        Welcome to ServiceNow UI Pages.
      </div>
    </j:if>
  </div>
</j:jelly>
```

**Client Script:**
```javascript
// No additional client logic needed - form handled by Jelly
```

**Processing Script:**
```javascript
// Form submission handled automatically by Jelly's param object
// The param.userName value is accessible in HTML via ${param.userName}
```

**How to Test:**
1. Navigate to: `https://<instance>.service-now.com/greeting_form.do`
2. Enter a name and click Submit
3. The page will reload and display your greeting

**Reference:** ServiceNow Jelly Cheatsheet[3]

---

### Example 3: Display Table Data Using GlideRecord

**Objective:** Query the Incident table and display results in a formatted table

**UI Page Name:** `incident_list_demo`

**HTML:**
```xml
<?xml version="1.0" encoding="utf-8"?>
<j:jelly trim="false" xmlns:j="jelly:core" xmlns:g="glide" xmlns:g2="null">
  <style>
    .data-table {
      width: 90%;
      margin: 20px auto;
      border-collapse: collapse;
    }
    .data-table th {
      background-color: #0072C6;
      color: white;
      padding: 12px;
      text-align: left;
      border: 1px solid #ddd;
    }
    .data-table td {
      padding: 10px;
      border: 1px solid #ddd;
    }
    .data-table tr:nth-child(even) {
      background-color: #f2f2f2;
    }
    .data-table tr:hover {
      background-color: #e8f4f8;
    }
    .page-title {
      text-align: center;
      color: #333;
      margin: 20px 0;
    }
  </style>
  
  <h2 class="page-title">Active Incidents</h2>
  
  <g:evaluate var="jvar_incident_list" object="true">
    var incidentList = [];
    var incidentRecord = new GlideRecord('incident');
    incidentRecord.addQuery('active', true);
    incidentRecord.orderByDesc('sys_created_on');
    incidentRecord.setLimit(10);
    incidentRecord.query();
    
    while (incidentRecord.next()) {
      incidentList.push({
        number: incidentRecord.number.toString(),
        short_desc: incidentRecord.short_description.toString(),
        priority: incidentRecord.priority.getDisplayValue(),
        state: incidentRecord.state.getDisplayValue()
      });
    }
    incidentList;
  </g:evaluate>
  
  <table class="data-table">
    <thead>
      <tr>
        <th>Number</th>
        <th>Short Description</th>
        <th>Priority</th>
        <th>State</th>
      </tr>
    </thead>
    <tbody>
      <j:forEach var="jvar_incident" items="${jvar_incident_list}">
        <tr>
          <td>${jvar_incident.number}</td>
          <td>${jvar_incident.short_desc}</td>
          <td>${jvar_incident.priority}</td>
          <td>${jvar_incident.state}</td>
        </tr>
      </j:forEach>
    </tbody>
  </table>
</j:jelly>
```

**Client Script:**
```javascript
// No client script needed - data rendered server-side
```

**Processing Script:**
```javascript
// GlideRecord query handled in <g:evaluate> block within HTML
```

**How to Test:**
Navigate to: `https://<instance>.service-now.com/incident_list_demo.do`

**Reference:** ServiceNow Community - Display Table Data in UI Page[40]

---

### Example 4: Form with Client-Side Validation

**Objective:** Create a form with JavaScript validation before submission

**UI Page Name:** `validated_form`

**HTML:**
```xml
<?xml version="1.0" encoding="utf-8"?>
<j:jelly trim="false" xmlns:j="jelly:core" xmlns:g="glide">
  <style>
    .form-wrapper {
      max-width: 600px;
      margin: 30px auto;
      padding: 30px;
      border: 2px solid #0072C6;
      border-radius: 8px;
      background-color: #f9f9f9;
    }
    .field-group {
      margin-bottom: 20px;
    }
    .field-group label {
      display: block;
      margin-bottom: 8px;
      font-weight: bold;
      color: #333;
    }
    .field-group input {
      width: 100%;
      padding: 10px;
      border: 1px solid #ccc;
      border-radius: 4px;
      font-size: 14px;
    }
    .error-msg {
      color: #d32f2f;
      font-size: 14px;
      margin-top: 10px;
      display: none;
    }
    .submit-btn {
      background-color: #0072C6;
      color: white;
      padding: 12px 30px;
      border: none;
      border-radius: 4px;
      cursor: pointer;
      font-size: 16px;
    }
    .submit-btn:hover {
      background-color: #005a9e;
    }
  </style>
  
  <div class="form-wrapper">
    <h2>User Registration Form</h2>
    <form id="registrationForm" onsubmit="return validateForm();">
      <div class="field-group">
        <label for="fullName">Full Name:</label>
        <input type="text" id="fullName" name="fullName" />
      </div>
      
      <div class="field-group">
        <label for="email">Email:</label>
        <input type="text" id="email" name="email" />
      </div>
      
      <div class="field-group">
        <label for="age">Age:</label>
        <input type="number" id="age" name="age" />
      </div>
      
      <div id="errorMessage" class="error-msg"></div>
      
      <div class="field-group">
        <button type="submit" class="submit-btn">Submit</button>
      </div>
    </form>
  </div>
</j:jelly>
```

**Client Script:**
```javascript
function validateForm() {
  var fullName = gel('fullName').value.trim();
  var email = gel('email').value.trim();
  var age = parseInt(gel('age').value, 10);
  var errorMsg = gel('errorMessage');
  
  // Reset error message
  errorMsg.style.display = 'none';
  errorMsg.innerText = '';
  
  // Validate full name
  if (fullName === '' || fullName.length < 3) {
    errorMsg.innerText = 'Please enter a valid name (minimum 3 characters)';
    errorMsg.style.display = 'block';
    return false;
  }
  
  // Validate email
  var emailPattern = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  if (!emailPattern.test(email)) {
    errorMsg.innerText = 'Please enter a valid email address';
    errorMsg.style.display = 'block';
    return false;
  }
  
  // Validate age
  if (isNaN(age) || age < 18 || age > 100) {
    errorMsg.innerText = 'Please enter a valid age between 18 and 100';
    errorMsg.style.display = 'block';
    return false;
  }
  
  // If all validations pass
  alert('Form submitted successfully!');
  return true;
}
```

**Processing Script:**
```javascript
// No server processing needed for this validation example
```

**How to Test:**
1. Navigate to the UI Page
2. Try submitting with invalid data to see validation messages
3. Submit with valid data to see success

**Reference:** ServiceNow Community - Form Validation[113]

---

### Example 5: Using URL Parameters (sysparm)

**Objective:** Accept and display URL parameters in a UI Page

**UI Page Name:** `url_param_demo`

**HTML:**
```xml
<?xml version="1.0" encoding="utf-8"?>
<j:jelly trim="false" xmlns:j="jelly:core" xmlns:g="glide">
  <style>
    .param-container {
      max-width: 700px;
      margin: 40px auto;
      padding: 30px;
      background: linear-gradient(to bottom, #f0f8ff, #e6f2ff);
      border-radius: 10px;
      box-shadow: 0 4px 6px rgba(0,0,0,0.1);
    }
    .param-box {
      background-color: white;
      padding: 20px;
      margin: 15px 0;
      border-left: 4px solid #0072C6;
      border-radius: 4px;
    }
    .param-label {
      font-weight: bold;
      color: #0072C6;
      margin-bottom: 8px;
    }
    .param-value {
      font-size: 18px;
      color: #333;
    }
  </style>
  
  <div class="param-container">
    <h2 style="text-align: center; color: #0072C6;">URL Parameter Display</h2>
    
    <div class="param-box">
      <div class="param-label">User ID Parameter:</div>
      <div class="param-value">
        <j:choose>
          <j:when test="${!empty(param.sysparm_user_id)}">
            ${param.sysparm_user_id}
          </j:when>
          <j:otherwise>
            <em>No user ID provided</em>
          </j:otherwise>
        </j:choose>
      </div>
    </div>
    
    <div class="param-box">
      <div class="param-label">Record ID Parameter:</div>
      <div class="param-value">
        <j:choose>
          <j:when test="${!empty(param.sysparm_record_id)}">
            ${param.sysparm_record_id}
          </j:when>
          <j:otherwise>
            <em>No record ID provided</em>
          </j:otherwise>
        </j:choose>
      </div>
    </div>
    
    <div class="param-box">
      <div class="param-label">Action Parameter:</div>
      <div class="param-value">
        <j:choose>
          <j:when test="${!empty(param.sysparm_action)}">
            ${param.sysparm_action}
          </j:when>
          <j:otherwise>
            <em>No action specified</em>
          </j:otherwise>
        </j:choose>
      </div>
    </div>
    
    <div style="margin-top: 30px; padding: 15px; background-color: #fff3cd; border-radius: 4px;">
      <strong>How to use:</strong><br/>
      Add parameters to URL like:<br/>
      <code>?sysparm_user_id=admin&amp;sysparm_record_id=12345&amp;sysparm_action=view</code>
    </div>
  </div>
</j:jelly>
```

**Client Script:**
```javascript
// Access URL parameters via client-side if needed
function getURLParameter(param) {
  var urlParams = new URLSearchParams(window.location.search);
  return urlParams.get(param);
}

// Example usage
// var userId = getURLParameter('sysparm_user_id');
```

**Processing Script:**
```javascript
// Parameters accessible via request object server-side
// var userId = request.getParameter('sysparm_user_id');
```

**How to Test:**
Navigate to: `https://<instance>.service-now.com/url_param_demo.do?sysparm_user_id=admin&sysparm_record_id=INC0001234&sysparm_action=view`

**Reference:** ServiceNow Community - Passing URL Parameters[46][51]

---

<a name="intermediate-examples"></a>
## 3. Intermediate Level Examples

### Example 6: UI Page with GlideAjax Integration

**Objective:** Use GlideAjax to fetch data asynchronously without page reload

**UI Page Name:** `glideajax_demo`

**HTML:**
```xml
<?xml version="1.0" encoding="utf-8"?>
<j:jelly trim="false" xmlns:j="jelly:core" xmlns:g="glide">
  <style>
    .ajax-container {
      max-width: 800px;
      margin: 30px auto;
      padding: 25px;
      border: 1px solid #ddd;
      border-radius: 8px;
    }
    .input-section {
      margin-bottom: 20px;
    }
    .input-section input {
      padding: 10px;
      width: 300px;
      border: 1px solid #ccc;
      border-radius: 4px;
    }
    .input-section button {
      padding: 10px 20px;
      background-color: #0072C6;
      color: white;
      border: none;
      border-radius: 4px;
      cursor: pointer;
      margin-left: 10px;
    }
    .result-section {
      margin-top: 20px;
      padding: 15px;
      background-color: #f5f5f5;
      border-radius: 4px;
      min-height: 50px;
    }
  </style>
  
  <div class="ajax-container">
    <h2>Incident Lookup using GlideAjax</h2>
    
    <div class="input-section">
      <label for="incidentNumber">Enter Incident Number:</label><br/>
      <input type="text" id="incidentNumber" placeholder="e.g., INC0010001" />
      <button onclick="lookupIncident()">Lookup</button>
    </div>
    
    <div id="resultArea" class="result-section">
      <em>Enter an incident number and click Lookup</em>
    </div>
  </div>
</j:jelly>
```

**Client Script:**
```javascript
function lookupIncident() {
  var incNumber = gel('incidentNumber').value.trim();
  var resultArea = gel('resultArea');
  
  if (incNumber === '') {
    resultArea.innerHTML = '<span style="color: red;">Please enter an incident number</span>';
    return;
  }
  
  resultArea.innerHTML = '<em>Loading...</em>';
  
  // Create GlideAjax call
  var ga = new GlideAjax('IncidentLookupAjax');
  ga.addParam('sysparm_name', 'getIncidentDetails');
  ga.addParam('sysparm_incident_number', incNumber);
  
  ga.getXMLAnswer(function(response) {
    if (response) {
      var data = JSON.parse(response);
      if (data.found) {
        resultArea.innerHTML = 
          '<strong>Incident Details:</strong><br/>' +
          '<strong>Number:</strong> ' + data.number + '<br/>' +
          '<strong>Short Description:</strong> ' + data.short_description + '<br/>' +
          '<strong>Priority:</strong> ' + data.priority + '<br/>' +
          '<strong>State:</strong> ' + data.state + '<br/>' +
          '<strong>Caller:</strong> ' + data.caller;
      } else {
        resultArea.innerHTML = '<span style="color: red;">Incident not found</span>';
      }
    } else {
      resultArea.innerHTML = '<span style="color: red;">Error retrieving data</span>';
    }
  });
}
```

**Processing Script:**
```javascript
// No processing script needed - handled by Script Include
```

**Script Include Name:** `IncidentLookupAjax`

**Script Include Code (create separately):**
```javascript
var IncidentLookupAjax = Class.create();
IncidentLookupAjax.prototype = Object.extendsObject(AbstractAjaxProcessor, {
  
  getIncidentDetails: function() {
    var incidentNumber = this.getParameter('sysparm_incident_number');
    var result = {};
    
    var incidentRecord = new GlideRecord('incident');
    if (incidentRecord.get('number', incidentNumber)) {
      result.found = true;
      result.number = incidentRecord.number.toString();
      result.short_description = incidentRecord.short_description.toString();
      result.priority = incidentRecord.priority.getDisplayValue();
      result.state = incidentRecord.state.getDisplayValue();
      result.caller = incidentRecord.caller_id.getDisplayValue();
    } else {
      result.found = false;
    }
    
    return JSON.stringify(result);
  },
  
  type: 'IncidentLookupAjax'
});
```

**How to Test:**
1. Create the Script Include first
2. Navigate to the UI Page
3. Enter a valid incident number and click Lookup

**Reference:** ServiceNow Community - GlideAjax Example Cheat Sheet[31][34]

---

### Example 7: Modal Popup using GlideModal

**Objective:** Open a UI Page as a modal dialog from a button

**UI Page Name:** `modal_launcher` (Main page)

**HTML:**
```xml
<?xml version="1.0" encoding="utf-8"?>
<j:jelly trim="false" xmlns:j="jelly:core" xmlns:g="glide">
  <style>
    .modal-demo {
      text-align: center;
      padding: 50px;
    }
    .open-modal-btn {
      padding: 15px 30px;
      font-size: 16px;
      background-color: #0072C6;
      color: white;
      border: none;
      border-radius: 5px;
      cursor: pointer;
    }
    .open-modal-btn:hover {
      background-color: #005a9e;
    }
  </style>
  
  <div class="modal-demo">
    <h2>GlideModal Demo</h2>
    <p>Click the button below to open a modal dialog</p>
    <button class="open-modal-btn" onclick="openCustomModal()">Open Modal</button>
  </div>
</j:jelly>
```

**Client Script:**
```javascript
function openCustomModal() {
  var modal = new GlideModal('custom_modal_content', false, 600);
  modal.setTitle('Custom Modal Window');
  modal.setPreference('sysparm_message', 'Hello from the modal!');
  modal.render();
}
```

**Processing Script:**
```javascript
// No processing script needed
```

**UI Page Name:** `custom_modal_content` (Modal content)

**HTML:**
```xml
<?xml version="1.0" encoding="utf-8"?>
<j:jelly trim="false" xmlns:j="jelly:core" xmlns:g="glide">
  <style>
    .modal-content {
      padding: 20px;
    }
    .modal-message {
      font-size: 18px;
      color: #333;
      margin-bottom: 20px;
    }
    .close-btn {
      padding: 10px 20px;
      background-color: #0072C6;
      color: white;
      border: none;
      border-radius: 4px;
      cursor: pointer;
    }
  </style>
  
  <div class="modal-content">
    <div class="modal-message">
      ${param.sysparm_message}
    </div>
    <p>This is a custom modal dialog created using GlideModal.</p>
    <button class="close-btn" onclick="closeModal()">Close</button>
  </div>
</j:jelly>
```

**Client Script (for modal content):**
```javascript
function closeModal() {
  GlideModal.prototype.destroy();
}
```

**How to Test:**
1. Create both UI Pages (modal_launcher and custom_modal_content)
2. Navigate to modal_launcher
3. Click the button to see the modal

**Reference:** David McDonald - GlideModal Usage and Examples[28]

---

### Example 8: UI Page with GlideDialogWindow

**Objective:** Use GlideDialogWindow to pass data between form and dialog

**UI Page Name:** `dialog_launcher`

**This example requires a UI Action to trigger it. Create on Incident table:**

**UI Action Name:** `Open_Comments_Dialog`
- **Table:** Incident
- **Action name:** open_comments_dialog
- **Form button:** True
- **Client:** True
- **Onclick:** openCommentsDialog()

**UI Action Script:**
```javascript
function openCommentsDialog() {
  var currentComments = g_form.getValue('comments');
  var incidentNumber = g_form.getValue('number');
  
  var dialog = new GlideDialogWindow('incident_comments_dialog');
  dialog.setTitle('Add Comments to ' + incidentNumber);
  dialog.setPreference('current_comments', currentComments);
  dialog.setPreference('incident_number', incidentNumber);
  dialog.render();
}
```

**UI Page Name:** `incident_comments_dialog`

**HTML:**
```xml
<?xml version="1.0" encoding="utf-8"?>
<j:jelly trim="false" xmlns:j="jelly:core" xmlns:g="glide" xmlns:g2="null">
  <g:evaluate var="jvar_current_comments">
    var currentComments = RP.getWindowProperties().get('current_comments');
    var incidentNumber = RP.getWindowProperties().get('incident_number');
  </g:evaluate>
  
  <style>
    .dialog-container {
      padding: 20px;
    }
    .existing-comments {
      background-color: #f5f5f5;
      padding: 10px;
      margin-bottom: 15px;
      border-radius: 4px;
    }
    textarea {
      width: 100%;
      min-height: 100px;
      padding: 10px;
      border: 1px solid #ccc;
      border-radius: 4px;
    }
  </style>
  
  <div class="dialog-container">
    <j:if test="${jvar_current_comments != null &amp;&amp; jvar_current_comments != ''}">
      <div class="existing-comments">
        <strong>Existing Comments:</strong><br/>
        ${jvar_current_comments}
      </div>
    </j:if>
    
    <label for="newComments"><strong>Add New Comments:</strong></label>
    <textarea id="newComments" name="newComments"></textarea>
  </div>
  
  <g:dialog_buttons_ok_cancel 
    ok="return validateAndSave();" 
    ok_type="button"
    cancel_type="button"/>
</j:jelly>
```

**Client Script:**
```javascript
function validateAndSave() {
  var comments = gel('newComments').value.trim();
  
  if (comments === '') {
    alert('Please enter comments before saving');
    return false;
  }
  
  // Close dialog and set value on parent form
  GlideDialogWindow.get().destroy();
  g_form.setValue('comments', comments);
  
  return false;
}
```

**Processing Script:**
```javascript
// No processing script needed
```

**How to Test:**
1. Create the UI Action on Incident table
2. Create the UI Page incident_comments_dialog
3. Open any incident record
4. Click the "Open Comments Dialog" button
5. Enter comments and click OK

**Reference:** ServiceNow Guru - GlideDialogWindow Advanced Popups[30]

---

### Example 9: Conditional Rendering with Jelly

**Objective:** Display different content based on conditions

**UI Page Name:** `conditional_demo`

**HTML:**
```xml
<?xml version="1.0" encoding="utf-8"?>
<j:jelly trim="false" xmlns:j="jelly:core" xmlns:g="glide" xmlns:g2="null">
  <g:evaluate var="jvar_user_info" object="true">
    var userInfo = {};
    userInfo.name = gs.getUserDisplayName();
    userInfo.roles = gs.getUser().getRoles().toString();
    userInfo.isAdmin = gs.hasRole('admin');
    userInfo.hour = new GlideDateTime().getHourLocalTime();
    userInfo;
  </g:evaluate>
  
  <style>
    .conditional-container {
      max-width: 800px;
      margin: 30px auto;
      padding: 25px;
    }
    .info-box {
      padding: 15px;
      margin: 15px 0;
      border-radius: 5px;
    }
    .greeting-box {
      background-color: #e3f2fd;
      border-left: 4px solid #2196f3;
    }
    .admin-box {
      background-color: #fff3e0;
      border-left: 4px solid #ff9800;
    }
    .user-box {
      background-color: #f1f8e9;
      border-left: 4px solid #8bc34a;
    }
  </style>
  
  <div class="conditional-container">
    <h2>Conditional Rendering Demo</h2>
    
    <!-- Time-based greeting -->
    <div class="info-box greeting-box">
      <strong>Time-based Greeting:</strong><br/>
      <j:choose>
        <j:when test="${jvar_user_info.hour &lt; 12}">
          <h3>Good Morning, ${jvar_user_info.name}! ☀️</h3>
        </j:when>
        <j:when test="${jvar_user_info.hour &lt; 18}">
          <h3>Good Afternoon, ${jvar_user_info.name}! 🌤️</h3>
        </j:when>
        <j:otherwise>
          <h3>Good Evening, ${jvar_user_info.name}! 🌙</h3>
        </j:otherwise>
      </j:choose>
    </div>
    
    <!-- Role-based content -->
    <j:if test="${jvar_user_info.isAdmin == true}">
      <div class="info-box admin-box">
        <strong>Admin Panel:</strong><br/>
        You have administrator privileges. You can access:<br/>
        - System Configuration<br/>
        - User Management<br/>
        - Security Settings
      </div>
    </j:if>
    
    <j:if test="${jvar_user_info.isAdmin == false}">
      <div class="info-box user-box">
        <strong>User Panel:</strong><br/>
        You have standard user privileges. Available options:<br/>
        - View Reports<br/>
        - Submit Requests<br/>
        - Update Profile
      </div>
    </j:if>
    
    <!-- Display user roles -->
    <div class="info-box">
      <strong>Your Roles:</strong><br/>
      <j:choose>
        <j:when test="${jvar_user_info.roles != ''}">
          ${jvar_user_info.roles}
        </j:when>
        <j:otherwise>
          <em>No roles assigned</em>
        </j:otherwise>
      </j:choose>
    </div>
  </div>
</j:jelly>
```

**Client Script:**
```javascript
// No client script needed - all logic handled server-side
```

**Processing Script:**
```javascript
// All logic in <g:evaluate> block
```

**How to Test:**
1. Navigate to the UI Page at different times of day
2. Log in as different users (admin vs non-admin)
3. Observe different content displayed

**Reference:** ServiceNow Community - Jelly Conditional Logic[79][82]

---

### Example 10: Creating Incident from UI Page Form

**Objective:** Submit form data and create a record using Processing Script

**UI Page Name:** `create_incident_form`

**HTML:**
```xml
<?xml version="1.0" encoding="utf-8"?>
<j:jelly trim="false" xmlns:j="jelly:core" xmlns:g="glide">
  <style>
    .incident-form-container {
      max-width: 700px;
      margin: 30px auto;
      padding: 30px;
      background-color: #ffffff;
      border-radius: 8px;
      box-shadow: 0 2px 4px rgba(0,0,0,0.1);
    }
    .form-field {
      margin-bottom: 20px;
    }
    .form-field label {
      display: block;
      margin-bottom: 8px;
      font-weight: bold;
      color: #333;
    }
    .form-field input[type="text"],
    .form-field textarea,
    .form-field select {
      width: 100%;
      padding: 10px;
      border: 1px solid #ddd;
      border-radius: 4px;
      font-size: 14px;
    }
    .form-field textarea {
      min-height: 100px;
      resize: vertical;
    }
    .submit-button {
      background-color: #0072C6;
      color: white;
      padding: 12px 30px;
      border: none;
      border-radius: 4px;
      cursor: pointer;
      font-size: 16px;
    }
    .submit-button:hover {
      background-color: #005a9e;
    }
    .success-message {
      padding: 15px;
      background-color: #d4edda;
      border: 1px solid #c3e6cb;
      border-radius: 4px;
      color: #155724;
      margin-bottom: 20px;
    }
  </style>
  
  <div class="incident-form-container">
    <h2>Create New Incident</h2>
    
    <j:if test="${!empty(jvar_success_msg)}">
      <div class="success-message">
        ${jvar_success_msg}
      </div>
    </j:if>
    
    <g:ui_form>
      <div class="form-field">
        <label for="caller">Caller:</label>
        <g:ui_reference name="caller_id" table="sys_user" field="name" 
                        id="caller" value="${gs.getUserID()}"/>
      </div>
      
      <div class="form-field">
        <label for="category">Category:</label>
        <select name="category" id="category">
          <option value="">-- Select Category --</option>
          <option value="inquiry">Inquiry / Help</option>
          <option value="software">Software</option>
          <option value="hardware">Hardware</option>
          <option value="network">Network</option>
          <option value="database">Database</option>
        </select>
      </div>
      
      <div class="form-field">
        <label for="short_desc">Short Description:</label>
        <input type="text" name="short_description" id="short_desc" required="required"/>
      </div>
      
      <div class="form-field">
        <label for="description">Description:</label>
        <textarea name="description" id="description"></textarea>
      </div>
      
      <div class="form-field">
        <input type="submit" value="Create Incident" class="submit-button"/>
      </div>
    </g:ui_form>
  </div>
</j:jelly>
```

**Client Script:**
```javascript
// Optional: Add client-side validation before form submission
```

**Processing Script:**
```javascript
// This script runs when the form is submitted (POST request)
if (typeof short_description != 'undefined' && short_description) {
  
  var incidentRecord = new GlideRecord('incident');
  incidentRecord.initialize();
  
  // Set field values from form
  if (typeof caller_id != 'undefined') {
    incidentRecord.caller_id = caller_id;
  }
  
  if (typeof category != 'undefined') {
    incidentRecord.category = category;
  }
  
  incidentRecord.short_description = short_description;
  
  if (typeof description != 'undefined') {
    incidentRecord.description = description;
  }
  
  // Insert the record
  var incidentSysId = incidentRecord.insert();
  
  // Set success message
  jvar_success_msg = 'Incident ' + incidentRecord.number + ' created successfully! ' +
                     'Sys ID: ' + incidentSysId;
  
  // Optional: Redirect to the created incident
  // response.sendRedirect('incident.do?sys_id=' + incidentSysId);
}
```

**How to Test:**
1. Navigate to the UI Page
2. Fill in the form fields
3. Click "Create Incident"
4. Verify the incident was created

**Reference:** ServiceNow Community - Creating Incident Form in UI Page[24]

---

<a name="advanced-examples"></a>
## 4. Advanced Level Examples

### Example 11: Dynamic Table with Filtering

**Objective:** Display data table with client-side filtering functionality

**UI Page Name:** `filtered_incident_table`

**HTML:**
```xml
<?xml version="1.0" encoding="utf-8"?>
<j:jelly trim="false" xmlns:j="jelly:core" xmlns:g="glide">
  <g:evaluate var="jvar_incidents" object="true">
    var incidents = [];
    var incRecord = new GlideRecord('incident');
    incRecord.addQuery('active', true);
    incRecord.orderByDesc('sys_created_on');
    incRecord.setLimit(50);
    incRecord.query();
    
    while (incRecord.next()) {
      incidents.push({
        sys_id: incRecord.sys_id.toString(),
        number: incRecord.number.toString(),
        short_description: incRecord.short_description.toString(),
        priority: incRecord.priority.toString(),
        priority_display: incRecord.priority.getDisplayValue(),
        state: incRecord.state.toString(),
        state_display: incRecord.state.getDisplayValue(),
        caller: incRecord.caller_id.getDisplayValue(),
        created_on: incRecord.sys_created_on.getDisplayValue()
      });
    }
    JSON.stringify(incidents);
  </g:evaluate>
  
  <style>
    .table-container {
      max-width: 95%;
      margin: 20px auto;
      padding: 20px;
    }
    .filter-section {
      margin-bottom: 20px;
      padding: 15px;
      background-color: #f5f5f5;
      border-radius: 5px;
    }
    .filter-section input, .filter-section select {
      padding: 8px;
      margin-right: 10px;
      border: 1px solid #ccc;
      border-radius: 3px;
    }
    .data-table {
      width: 100%;
      border-collapse: collapse;
      background-color: white;
    }
    .data-table th {
      background-color: #0072C6;
      color: white;
      padding: 12px;
      text-align: left;
      border: 1px solid #ddd;
      cursor: pointer;
    }
    .data-table th:hover {
      background-color: #005a9e;
    }
    .data-table td {
      padding: 10px;
      border: 1px solid #ddd;
    }
    .data-table tr:nth-child(even) {
      background-color: #f9f9f9;
    }
    .data-table tr:hover {
      background-color: #e8f4f8;
    }
    .record-count {
      margin-top: 10px;
      font-weight: bold;
      color: #333;
    }
  </style>
  
  <div class="table-container">
    <h2>Incident Management Dashboard</h2>
    
    <div class="filter-section">
      <input type="text" id="searchBox" placeholder="Search..." onkeyup="filterTable()"/>
      
      <select id="priorityFilter" onchange="filterTable()">
        <option value="">All Priorities</option>
        <option value="1">1 - Critical</option>
        <option value="2">2 - High</option>
        <option value="3">3 - Moderate</option>
        <option value="4">4 - Low</option>
        <option value="5">5 - Planning</option>
      </select>
      
      <select id="stateFilter" onchange="filterTable()">
        <option value="">All States</option>
        <option value="1">New</option>
        <option value="2">In Progress</option>
        <option value="3">On Hold</option>
        <option value="6">Resolved</option>
        <option value="7">Closed</option>
      </select>
      
      <button onclick="resetFilters()" style="padding: 8px 15px; cursor: pointer;">Reset</button>
    </div>
    
    <table class="data-table" id="incidentTable">
      <thead>
        <tr>
          <th onclick="sortTable(0)">Number</th>
          <th onclick="sortTable(1)">Short Description</th>
          <th onclick="sortTable(2)">Priority</th>
          <th onclick="sortTable(3)">State</th>
          <th onclick="sortTable(4)">Caller</th>
          <th onclick="sortTable(5)">Created</th>
        </tr>
      </thead>
      <tbody id="tableBody">
      </tbody>
    </table>
    
    <div class="record-count" id="recordCount"></div>
  </div>
  
  <script>
    var incidentData = ${jvar_incidents};
  </script>
</j:jelly>
```

**Client Script:**
```javascript
// Store original data
var allIncidents = incidentData;
var currentSort = {column: -1, ascending: true};

// Initialize table on page load
window.onload = function() {
  displayIncidents(allIncidents);
};

function displayIncidents(incidents) {
  var tbody = gel('tableBody');
  tbody.innerHTML = '';
  
  for (var i = 0; i < incidents.length; i++) {
    var row = tbody.insertRow();
    row.insertCell(0).textContent = incidents[i].number;
    row.insertCell(1).textContent = incidents[i].short_description;
    row.insertCell(2).textContent = incidents[i].priority_display;
    row.insertCell(3).textContent = incidents[i].state_display;
    row.insertCell(4).textContent = incidents[i].caller;
    row.insertCell(5).textContent = incidents[i].created_on;
    
    // Make row clickable
    row.style.cursor = 'pointer';
    row.onclick = (function(sysId) {
      return function() {
        window.location.href = 'incident.do?sys_id=' + sysId;
      };
    })(incidents[i].sys_id);
  }
  
  updateRecordCount(incidents.length, allIncidents.length);
}

function filterTable() {
  var searchText = gel('searchBox').value.toLowerCase();
  var priorityFilter = gel('priorityFilter').value;
  var stateFilter = gel('stateFilter').value;
  
  var filtered = allIncidents.filter(function(incident) {
    // Text search
    var matchesSearch = searchText === '' || 
      incident.number.toLowerCase().indexOf(searchText) > -1 ||
      incident.short_description.toLowerCase().indexOf(searchText) > -1 ||
      incident.caller.toLowerCase().indexOf(searchText) > -1;
    
    // Priority filter
    var matchesPriority = priorityFilter === '' || incident.priority === priorityFilter;
    
    // State filter
    var matchesState = stateFilter === '' || incident.state === stateFilter;
    
    return matchesSearch && matchesPriority && matchesState;
  });
  
  displayIncidents(filtered);
}

function resetFilters() {
  gel('searchBox').value = '';
  gel('priorityFilter').value = '';
  gel('stateFilter').value = '';
  displayIncidents(allIncidents);
}

function sortTable(columnIndex) {
  var ascending = currentSort.column === columnIndex ? !currentSort.ascending : true;
  currentSort = {column: columnIndex, ascending: ascending};
  
  var sortedData = allIncidents.slice().sort(function(a, b) {
    var aVal, bVal;
    
    switch(columnIndex) {
      case 0: aVal = a.number; bVal = b.number; break;
      case 1: aVal = a.short_description; bVal = b.short_description; break;
      case 2: aVal = parseInt(a.priority); bVal = parseInt(b.priority); break;
      case 3: aVal = parseInt(a.state); bVal = parseInt(b.state); break;
      case 4: aVal = a.caller; bVal = b.caller; break;
      case 5: aVal = a.created_on; bVal = b.created_on; break;
      default: return 0;
    }
    
    if (aVal < bVal) return ascending ? -1 : 1;
    if (aVal > bVal) return ascending ? 1 : -1;
    return 0;
  });
  
  allIncidents = sortedData;
  filterTable();
}

function updateRecordCount(displayed, total) {
  gel('recordCount').textContent = 'Showing ' + displayed + ' of ' + total + ' records';
}
```

**Processing Script:**
```javascript
// No processing script needed
```

**How to Test:**
1. Navigate to the UI Page
2. Try searching, filtering by priority/state
3. Click column headers to sort
4. Click rows to open incidents

**Reference:** ServiceNow Community - Display Table Data[40]

---

### Example 12: Multi-Step Wizard Form

**Objective:** Create a multi-step form with progress indicator

**UI Page Name:** `wizard_demo`

**HTML:**
```xml
<?xml version="1.0" encoding="utf-8"?>
<j:jelly trim="false" xmlns:j="jelly:core" xmlns:g="glide">
  <style>
    .wizard-container {
      max-width: 800px;
      margin: 30px auto;
      padding: 30px;
      background-color: #ffffff;
      border-radius: 8px;
      box-shadow: 0 2px 10px rgba(0,0,0,0.1);
    }
    .progress-bar {
      display: flex;
      justify-content: space-between;
      margin-bottom: 40px;
      position: relative;
    }
    .progress-bar::before {
      content: '';
      position: absolute;
      top: 20px;
      left: 0;
      right: 0;
      height: 2px;
      background-color: #e0e0e0;
      z-index: -1;
    }
    .step {
      flex: 1;
      text-align: center;
    }
    .step-circle {
      width: 40px;
      height: 40px;
      border-radius: 50%;
      background-color: #e0e0e0;
      color: #666;
      display: flex;
      align-items: center;
      justify-content: center;
      margin: 0 auto 10px;
      font-weight: bold;
      transition: all 0.3s;
    }
    .step.active .step-circle {
      background-color: #0072C6;
      color: white;
    }
    .step.completed .step-circle {
      background-color: #4caf50;
      color: white;
    }
    .step-label {
      font-size: 14px;
      color: #666;
    }
    .step.active .step-label {
      color: #0072C6;
      font-weight: bold;
    }
    .wizard-content {
      min-height: 300px;
    }
    .wizard-step {
      display: none;
    }
    .wizard-step.active {
      display: block;
    }
    .form-group {
      margin-bottom: 20px;
    }
    .form-group label {
      display: block;
      margin-bottom: 8px;
      font-weight: bold;
    }
    .form-group input,
    .form-group select,
    .form-group textarea {
      width: 100%;
      padding: 10px;
      border: 1px solid #ddd;
      border-radius: 4px;
    }
    .button-group {
      display: flex;
      justify-content: space-between;
      margin-top: 30px;
    }
    .btn {
      padding: 10px 25px;
      border: none;
      border-radius: 4px;
      cursor: pointer;
      font-size: 14px;
    }
    .btn-primary {
      background-color: #0072C6;
      color: white;
    }
    .btn-secondary {
      background-color: #6c757d;
      color: white;
    }
    .btn:disabled {
      background-color: #ccc;
      cursor: not-allowed;
    }
  </style>
  
  <div class="wizard-container">
    <h2>Service Request Wizard</h2>
    
    <div class="progress-bar">
      <div class="step active" id="progress-step-1">
        <div class="step-circle">1</div>
        <div class="step-label">Basic Info</div>
      </div>
      <div class="step" id="progress-step-2">
        <div class="step-circle">2</div>
        <div class="step-label">Details</div>
      </div>
      <div class="step" id="progress-step-3">
        <div class="step-circle">3</div>
        <div class="step-label">Review</div>
      </div>
    </div>
    
    <div class="wizard-content">
      <!-- Step 1 -->
      <div class="wizard-step active" id="step-1">
        <h3>Step 1: Basic Information</h3>
        <div class="form-group">
          <label for="requester_name">Requester Name:</label>
          <input type="text" id="requester_name" />
        </div>
        <div class="form-group">
          <label for="requester_email">Email:</label>
          <input type="email" id="requester_email" />
        </div>
        <div class="form-group">
          <label for="department">Department:</label>
          <select id="department">
            <option value="">-- Select --</option>
            <option value="IT">IT</option>
            <option value="HR">HR</option>
            <option value="Finance">Finance</option>
            <option value="Operations">Operations</option>
          </select>
        </div>
      </div>
      
      <!-- Step 2 -->
      <div class="wizard-step" id="step-2">
        <h3>Step 2: Request Details</h3>
        <div class="form-group">
          <label for="request_type">Request Type:</label>
          <select id="request_type">
            <option value="">-- Select --</option>
            <option value="Software">Software Access</option>
            <option value="Hardware">Hardware Request</option>
            <option value="Access">Access Request</option>
            <option value="Other">Other</option>
          </select>
        </div>
        <div class="form-group">
          <label for="short_description">Short Description:</label>
          <input type="text" id="short_description" />
        </div>
        <div class="form-group">
          <label for="detailed_description">Detailed Description:</label>
          <textarea id="detailed_description" rows="5"></textarea>
        </div>
      </div>
      
      <!-- Step 3 -->
      <div class="wizard-step" id="step-3">
        <h3>Step 3: Review and Submit</h3>
        <div id="review-content" style="background-color: #f5f5f5; padding: 20px; border-radius: 4px;">
          <!-- Review content will be populated by JavaScript -->
        </div>
      </div>
    </div>
    
    <div class="button-group">
      <button class="btn btn-secondary" id="prevBtn" onclick="changeStep(-1)" disabled="disabled">Previous</button>
      <button class="btn btn-primary" id="nextBtn" onclick="changeStep(1)">Next</button>
    </div>
  </div>
</j:jelly>
```

**Client Script:**
```javascript
var currentStep = 1;
var totalSteps = 3;

function changeStep(direction) {
  // Validate current step before proceeding
  if (direction === 1 && !validateStep(currentStep)) {
    return;
  }
  
  // Hide current step
  gel('step-' + currentStep).classList.remove('active');
  gel('progress-step-' + currentStep).classList.remove('active');
  
  // Mark as completed if moving forward
  if (direction === 1) {
    gel('progress-step-' + currentStep).classList.add('completed');
  }
  
  // Update current step
  currentStep += direction;
  
  // Show new step
  gel('step-' + currentStep).classList.add('active');
  gel('progress-step-' + currentStep).classList.add('active');
  
  // If on review step, populate review content
  if (currentStep === 3) {
    populateReview();
  }
  
  // Update button states
  updateButtons();
}

function validateStep(step) {
  var isValid = true;
  var errorMsg = '';
  
  if (step === 1) {
    var name = gel('requester_name').value.trim();
    var email = gel('requester_email').value.trim();
    var dept = gel('department').value;
    
    if (name === '' || email === '' || dept === '') {
      errorMsg = 'Please fill in all required fields in Step 1';
      isValid = false;
    }
  } else if (step === 2) {
    var reqType = gel('request_type').value;
    var shortDesc = gel('short_description').value.trim();
    
    if (reqType === '' || shortDesc === '') {
      errorMsg = 'Please fill in all required fields in Step 2';
      isValid = false;
    }
  }
  
  if (!isValid) {
    alert(errorMsg);
  }
  
  return isValid;
}

function populateReview() {
  var reviewHTML = '<h4>Please review your information:</h4>';
  reviewHTML += '<p><strong>Requester Name:</strong> ' + gel('requester_name').value + '</p>';
  reviewHTML += '<p><strong>Email:</strong> ' + gel('requester_email').value + '</p>';
  reviewHTML += '<p><strong>Department:</strong> ' + gel('department').value + '</p>';
  reviewHTML += '<p><strong>Request Type:</strong> ' + gel('request_type').value + '</p>';
  reviewHTML += '<p><strong>Short Description:</strong> ' + gel('short_description').value + '</p>';
  reviewHTML += '<p><strong>Detailed Description:</strong> ' + gel('detailed_description').value + '</p>';
  
  gel('review-content').innerHTML = reviewHTML;
}

function updateButtons() {
  var prevBtn = gel('prevBtn');
  var nextBtn = gel('nextBtn');
  
  // Update Previous button
  if (currentStep === 1) {
    prevBtn.disabled = true;
  } else {
    prevBtn.disabled = false;
  }
  
  // Update Next/Submit button
  if (currentStep === totalSteps) {
    nextBtn.textContent = 'Submit';
    nextBtn.onclick = submitWizard;
  } else {
    nextBtn.textContent = 'Next';
    nextBtn.onclick = function() { changeStep(1); };
  }
}

function submitWizard() {
  // Here you would typically submit the form data
  alert('Form submitted successfully!\n\nIn a real implementation, this would create a record in ServiceNow.');
  
  // Optionally redirect or reset the form
  // window.location.href = 'some_confirmation_page.do';
}
```

**Processing Script:**
```javascript
// Add processing logic here if you want to handle form submission server-side
```

**How to Test:**
1. Navigate to the UI Page
2. Fill in Step 1 and click Next
3. Fill in Step 2 and click Next
4. Review your entries in Step 3
5. Click Submit

**Reference:** ServiceNow Community - Multi-Step Form Widget[61]

---

### Example 13: File Attachment Handler

**Objective:** Allow users to attach files via UI Page

**Note:** File attachment in UI Pages requires careful handling. This example shows a basic implementation.

**UI Page Name:** `file_upload_demo`

**HTML:**
```xml
<?xml version="1.0" encoding="utf-8"?>
<j:jelly trim="false" xmlns:j="jelly:core" xmlns:g="glide">
  <style>
    .upload-container {
      max-width: 700px;
      margin: 30px auto;
      padding: 30px;
      background-color: #ffffff;
      border: 2px dashed #0072C6;
      border-radius: 8px;
    }
    .upload-area {
      text-align: center;
      padding: 40px;
      background-color: #f5f8fa;
      border-radius: 5px;
      margin-bottom: 20px;
    }
    .file-input {
      display: none;
    }
    .upload-btn {
      padding: 12px 30px;
      background-color: #0072C6;
      color: white;
      border: none;
      border-radius: 4px;
      cursor: pointer;
      font-size: 16px;
    }
    .file-list {
      margin-top: 20px;
    }
    .file-item {
      padding: 10px;
      background-color: #f5f5f5;
      margin-bottom: 10px;
      border-radius: 4px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
  </style>
  
  <div class="upload-container">
    <h2>File Upload Demo</h2>
    
    <div class="upload-area">
      <p>Click the button below to select files for upload</p>
      <input type="file" id="fileInput" class="file-input" multiple="multiple" onchange="handleFiles()"/>
      <button class="upload-btn" onclick="gel('fileInput').click()">Choose Files</button>
    </div>
    
    <div class="file-list" id="fileList"></div>
    
    <div style="margin-top: 20px; padding: 15px; background-color: #fff3cd; border-radius: 4px;">
      <strong>Note:</strong> This is a simplified demo. In production, you would typically:<br/>
      - Use ServiceNow's attachment API<br/>
      - Implement proper file validation<br/>
      - Add progress indicators<br/>
      - Handle errors gracefully
    </div>
  </div>
</j:jelly>
```

**Client Script:**
```javascript
function handleFiles() {
  var fileInput = gel('fileInput');
  var fileList = gel('fileList');
  var files = fileInput.files;
  
  fileList.innerHTML = '';
  
  if (files.length === 0) {
    fileList.innerHTML = '<p>No files selected</p>';
    return;
  }
  
  for (var i = 0; i < files.length; i++) {
    var file = files[i];
    var fileItem = document.createElement('div');
    fileItem.className = 'file-item';
    
    var fileInfo = document.createElement('span');
    fileInfo.textContent = file.name + ' (' + formatFileSize(file.size) + ')';
    
    var uploadBtn = document.createElement('button');
    uploadBtn.textContent = 'Upload';
    uploadBtn.onclick = (function(f) {
      return function() {
        uploadFile(f);
      };
    })(file);
    
    fileItem.appendChild(fileInfo);
    fileItem.appendChild(uploadBtn);
    fileList.appendChild(fileItem);
  }
}

function formatFileSize(bytes) {
  if (bytes === 0) return '0 Bytes';
  var k = 1024;
  var sizes = ['Bytes', 'KB', 'MB', 'GB'];
  var i = Math.floor(Math.log(bytes) / Math.log(k));
  return Math.round(bytes / Math.pow(k, i) * 100) / 100 + ' ' + sizes[i];
}

function uploadFile(file) {
  // In a real implementation, you would use ServiceNow's Attachment API
  // This is a simplified demonstration
  alert('Upload functionality would be implemented here using:\n' +
        '- GlideAjax to call a Script Include\n' +
        '- The Script Include would handle the attachment upload\n' +
        '- File: ' + file.name);
}
```

**Processing Script:**
```javascript
// File uploads typically handled via GlideAjax and Script Includes
```

**Reference:** ServiceNow Community - File Attachment in UI Page[63][66]

---

<a name="jelly-reference"></a>
## 5. Jelly Scripting Reference

### Jelly Namespaces

**j namespace** - Standard Jelly tags (from Apache Jelly)
**g namespace** - ServiceNow-specific tags
**j2 and g2 namespaces** - Phase 2 processing (never cached)

**Reference:** ServiceNow Jelly Syntax Extensions[114][148]

### Common Jelly Tags

#### 1. Evaluate (Execute JavaScript)

```xml
<g:evaluate var="jvar_variable_name" object="true">
  var myVar = "some value";
  var gr = new GlideRecord('incident');
  gr.query();
  myVar; // Return value
</g:evaluate>
```

#### 2. Conditional Statements

```xml
<!-- Simple If -->
<j:if test="${jvar_value == 'test'}">
  Content to display if true
</j:if>

<!-- If-Else with Choose -->
<j:choose>
  <j:when test="${jvar_number &lt; 10}">
    Less than 10
  </j:when>
  <j:when test="${jvar_number &lt; 20}">
    Between 10 and 20
  </j:when>
  <j:otherwise>
    Greater than or equal to 20
  </j:otherwise>
</j:choose>
```

#### 3. Loops

```xml
<!-- While Loop -->
<g:evaluate var="jvar_record" object="true">
  var gr = new GlideRecord('incident');
  gr.query();
  gr;
</g:evaluate>

<j:while test="${jvar_record.next()}">
  <p>${jvar_record.number}</p>
</j:while>

<!-- ForEach Loop -->
<g:evaluate var="jvar_array">
  var items = ['Item1', 'Item2', 'Item3'];
</g:evaluate>

<j:forEach var="jvar_item" items="${jvar_array}">
  <li>${jvar_item}</li>
</j:forEach>
```

#### 4. Set Variables

```xml
<j:set var="jvar_my_variable" value="Some Value"/>
<p>The value is: ${jvar_my_variable}</p>
```

#### 5. UI Components

```xml
<!-- Reference Field -->
<g:ui_reference 
  name="field_name" 
  table="sys_user" 
  field="name" 
  id="field_id"
  value="${default_value}"/>

<!-- Choice List -->
<g:ui_choicelist 
  name="priority" 
  table="incident" 
  field="priority"/>

<!-- Date Picker -->
<g:ui_date_picker 
  name="start_date" 
  id="start_date"/>
```

### Variable Syntax

**Phase 1 (Cached):** `${variable_name}`
**Phase 2 (Not Cached):** `$[variable_name]`

### Accessing Parameters

**From URL:** `${param.sysparm_name}`
**From Request:** Use `request.getParameter('name')` in evaluate blocks

### Best Practices

1. **Use jvar_ prefix** for variables created in evaluate blocks
2. **Choose appropriate phase** - Use phase 1 for static content, phase 2 for dynamic
3. **Minimize server-side logic** - Move complex logic to Script Includes
4. **Use comments** - Document complex Jelly code
5. **Test thoroughly** - Jelly errors can be hard to debug

**Reference:** ServiceNow Jelly Cheatsheet[3], Introduction to Jelly Script[2]

---

<a name="best-practices"></a>
## 6. Best Practices

### Security

1. **Access Control** - Always implement proper ACLs for UI Pages
2. **Input Validation** - Validate all user input both client and server-side
3. **Escape Output** - Prevent XSS attacks by escaping user-generated content
4. **Use HTTPS** - Ensure all UI Pages are accessed over secure connections

### Performance

1. **Limit Data** - Use `setLimit()` on GlideRecord queries
2. **Cache Appropriately** - Understand Jelly phase 1 vs phase 2 caching
3. **Minimize DOM Manipulation** - Avoid excessive client-side DOM changes
4. **Optimize Queries** - Add proper query conditions to reduce data retrieval

### Code Quality

1. **Modular Design** - Break complex UI Pages into UI Macros
2. **Meaningful Names** - Use descriptive variable and function names (avoid 'gr', 'q')
3. **Code Comments** - Document complex logic
4. **Error Handling** - Implement try-catch blocks and user-friendly error messages
5. **Testing** - Test in PDI before moving to production

### Maintainability

1. **Update Sets** - Always capture UI Pages in update sets
2. **Version Control** - Consider external version control for complex pages
3. **Documentation** - Maintain documentation of custom UI Pages
4. **Avoid Customizing OOB** - Clone and modify rather than customizing out-of-box UI Pages

**Reference:** ServiceNow Development Best Practices[151], DOM Manipulation Best Practices[142]

---

<a name="resources"></a>
## 7. Resources and References

### Official ServiceNow Documentation

1. **UI Pages Documentation**
   - https://docs.servicenow.com/bundle/xanadu-application-development/page/script/server-scripting/reference/r_UIPages.html

2. **Creating Custom UI Pages**
   - https://docs.servicenow.com/bundle/xanadu-application-development/page/script/general-scripting/concept/create-custom-ui-pages.html

3. **ServiceNow Developer Portal**
   - https://developer.servicenow.com/

### ServiceNow Community Articles

1. **Introduction to Jelly Script in ServiceNow**
   - https://www.servicenow.com/community/developer-articles/introduction-to-jelly-script-in-servicenow-1/ta-p/2673612

2. **Demonstration of UI Pages - Making Incident Form**
   - https://www.servicenow.com/community/developer-articles/demonstration-of-ui-pages-making-incident-form-in-ui-page/ta-p/2302761

3. **GlideAjax Example Cheat Sheet**
   - https://www.servicenow.com/community/developer-articles/glideajax-example-cheat-sheet-updated/ta-p/2323817

### Third-Party Resources

1. **ServiceNow Guru - GlideDialogWindow**
   - https://servicenowguru.com/system-ui/glidedialogwindow-advanced-popups-ui-pages/

2. **ServiceNow Guru - UI Messages Cheat Sheet**
   - https://servicenowguru.com/scripting/ui-info-error-message-cheat-sheet/

3. **David McDonald - GlideModal Usage**
   - https://davidmac.pro/posts/2022-02-08-glidemodal/
  
4. **Aakash Garg @ Medium - Introduction To ServiceNow — Jelly Scripting**
   - https://medium.com/@aakashgarg3108/introduction-to-servicenow-jelly-scripting-509a51c64147

### GitHub Resources

1. **Jelly Scripting Cheatsheet**
   - https://gist.github.com/nguyen0096/4d7f239689be0aac559c75b73acfdcb2

2. **UI Page Jelly Examples**
   - https://gist.github.com/cmcdevitt/28e7468a225c0e52bfdb6123ebc33650

3. **ServiceNow Code Snippets Repository**
   - https://github.com/ServiceNowDevProgram/code-snippets

### YouTube Tutorials

1. **ServiceNow UI Pages Tutorial | ServiceNow Basics**
   - https://www.youtube.com/watch?v=p7amJUjbnds
   - ServiceNow 911 Channel

2. **ServiceNow UI Pages Explained in Detail**
   - https://www.youtube.com/watch?v=xt8SjqAwl7c
   - Uday Gadiparthi

3. **Client Script and Processing Script in ServiceNow UI Pages**
   - https://www.youtube.com/watch?v=bbO8SHpno30
   - SAASWITHSERVICENOW Channel

4. **Unlocking the Power of UI Pages**
   - https://www.youtube.com/watch?v=ELz0fhNvddg
   - TechnoMonk Channel

5. **Day 7 | ServiceNow Scripting - Jelly Script - UI Pages**
   - https://www.youtube.com/watch?v=2vepFWjRZQc

6. **ServiceNow Tutorial Playlist**
   - https://www.youtube.com/playlist?list=PLrmQ9R9YkZmvGlU6zRVvtwQVndoXkvP0O
  
7. **Call UI Script from UI Page**
   - https://www.youtube.com/watch?v=iW0Q3xSMzBY

     
### Cheat Sheets & Quick References

1. **ServiceNow Developer Cheat Sheet (PDF)**
   - Available in ServiceNow Community

2. **GlideRecord Query Cheat Sheet**
   - https://servicenowguru.com/scripting/gliderecord-query-cheat-sheet/

3. **User Object Cheat Sheet**
   - https://servicenowguru.com/scripting/user-object-cheat-sheet/

### Books

1. **"Mastering ServiceNow Scripting"** by Martin Wood
   - Chapter on Jelly Scripting
   - Available on O'Reilly Learning Platform

### Community Forums

1. **ServiceNow Community Developer Forum**
   - https://www.servicenow.com/community/developer-forum/bd-p/developer-forum

2. **Reddit - r/servicenow**
   - https://www.reddit.com/r/servicenow/

---

## Practice Exercises

### Beginner Level
1. Create a UI Page that displays current user information
2. Build a simple calculator using UI Page
3. Create a UI Page that displays records based on URL parameter

### Intermediate Level
1. Build a search interface with GlideAjax
2. Create a multi-tab UI Page with different content sections
3. Implement a modal form that updates a record

### Advanced Level
1. Build a complete dashboard with charts and data visualization
2. Create a wizard that creates multiple related records
3. Implement a real-time data refresh using AJAX polling

---

## Conclusion

This guide covers UI Page development from basic concepts to advanced implementations. Practice each example in your PDI instance to build proficiency. Remember:

- Start with simple examples and gradually increase complexity
- Always test thoroughly before deploying to production
- Follow ServiceNow best practices and coding standards
- Leverage community resources and documentation
- Keep security and performance in mind

**Happy Coding in ServiceNow!**

---

**Document Version:** 1.0  
**Last Updated:** October 2025  
**For:** ServiceNow Platform  
**Tested On:** ServiceNow PDI Instances

---

## Appendix: Quick Command Reference

### Accessing UI Pages
```
https://<instance>.service-now.com/<page_name>.do
```

### Creating UI Page Navigation
**Filter:** `System UI > UI Pages`

### Common GlideRecord Pattern
```javascript
var gr = new GlideRecord('table_name');
gr.addQuery('field', 'value');
gr.query();
while (gr.next()) {
  // Process records
}
```

### Common GlideAjax Pattern
```javascript
var ga = new GlideAjax('ScriptIncludeName');
ga.addParam('sysparm_name', 'methodName');
ga.addParam('sysparm_param', value);
ga.getXMLAnswer(callback);
```

### Common Modal Pattern
```javascript
var gm = new GlideModal('ui_page_name', false, width);
gm.setTitle('Title');
gm.setPreference('param', value);
gm.render();
```

---

*This document is a community resource. All code examples are provided as-is for educational purposes. Always test in a non-production environment first.*
