> **Note:** All images in this manual are hosted on GitHub’s online servers.  
> Please ensure you have an active internet connection to view them properly.
# An Interactive Web Portal to Facilitate Non-Confidential Medical Data Sharing on Keratoconus (KC)
## System Usage Documentation ()
###  Login User Guide

#### 1. Overview

The application provides:
- A Login page for existing users.
- A Registration page for new users (Personal Information + Clinic Information).
- Clinic selection that searches a backend-provided clinic list and auto-fills country/state.
- Admin login detection that redirects administrators to the admin area.

API endpoints used by the frontend (development):
- Login: `POST /api/auth/login`
- Register: `POST /api/auth/register`
- Clinic list: `GET /api/clinic/list`

(The frontend may be proxied to a backend host during development — see project setup for proxy settings.)

#### 2. Login (Sign In)

1. Open the Sign In page.
2. Enter your credentials:
   - Email (or username if configured)
   - Password
3. Optional: select "Remember me" to persist login state.
4. Click **Login**.

Behavior:
- On successful login the backend returns an access token and user data.
- The app stores the access token in `localStorage` under `token` and user info under `user`.
- Normal users are redirected to the main dashboard (`/`).
- Admin users are redirected to the admin area (`/admin` or `/admin/users` depending on routes).
- If login fails, a message will display the failure reason.

Admin fallback:
- If the app uses a local fallback for identifying admin accounts, entering the designated admin credentials (e.g. `admin@test.com` / `admin123`) will be treated as an admin login if backend role is not returned.

Example login request payload:
```json
{
  "username": "alice@example.com",
  "password": "password1"
}
```

<img width="700" height="530" alt="登陆页面" src="https://github.com/user-attachments/assets/f20e0807-ce48-4189-97c4-487f02fbf7b4" />

#### 3. Registration (Sign Up)

Registration form has two sections:

A. Personal Information (submitted to `/api/auth/register`):
- Email (required) — used for login and recovery.
- Password (required) — choose a secure password.
- Phone (required) — contact phone number.
- First Name (required)
- Last Name (required)

<img width="500" height="412" alt="image" src="https://github.com/user-attachments/assets/1159c48d-ac45-49d3-bbfd-31e9c2e2df6c" />


B. Clinic Information (select from a list populated from `/api/clinic/list`):
- Clinic Name — start typing keywords to search clinics (client-side filter of the fetched list). Select your clinic from the dropdown.
- Country — automatically filled after selecting a clinic.
- State / Province — automatically filled after selecting a clinic.

<img width="500" height="351" alt="image" src="https://github.com/user-attachments/assets/a841a734-ef5e-4b0a-99b2-9d88c1c561a7" />


Important:
- The registration request sends `clinicId` (the numeric clinic identifier) to the backend. The clinic selection component stores the clinic's id as the form value.
- Country and State fields are read-only and are populated from the selected clinic.

Example registration payload (personal info):
```json
{
  "email": "alice@example.com",
  "password": "password1",
  "phone": "0431123456",
  "firstName": "Alice",
  "lastName": "Smith",
  "clinicId": 1
}
```
Steps to register:
1. Fill Personal Information.
2. In Clinic Name, type part of the clinic name (e.g., "Harbor") and choose the correct clinic from the dropdown.
3. Verify Country and State are populated.
4. Click **Register**.
5. On success, you will be redirected to the Login page.

#### 4. Clinic Search & Selection Details

- On initial page load the frontend requests `/api/clinic/list` once and caches the results in memory.
- The Clinic Name field is a searchable Select. Typing filters the cached list by clinic name (case-insensitive).
- Selecting an option sets the `clinicId` form value and fills `clinicCountry` and `clinicState`.
- If your clinic is not listed, contact your administrator or ask them to add the clinic in the Admin interface.

Note: If you prefer remote server-side search for clinics (large dataset), the component can be switched to call a `GET /api/clinic/search?q=...` endpoint on input; contact maintainers to enable server-side search.

#### 5. Error Handling & Troubleshooting

Common issues and fixes:

- 403 Forbidden when fetching clinics or logging in:
  - Check backend security configuration — ensure `/api/clinic/list` and `/api/auth/**` are permitted for anonymous access if expected.
  - If the backend requires authentication, obtain a token and include `Authorization: Bearer <token>` (not typical for clinic list).
  - Confirm the frontend is pointing to the correct backend URL (see environment variables or `src/api/client.js`).

- No popup messages (Ant Design `message` does not show):
  - Ensure Ant Design styles are imported (e.g., `import 'antd/dist/antd.css'` or `import 'antd/dist/reset.css'` in `src/index.js`).
  - AntD v5 supports React 16–18. If using React 19, some global components may not work — consider using browser `alert()` as a fallback or downgrade React to 18.2.0.

- Clinic list empty or missing clinics:
  - Confirm backend `GET /api/clinic/list` returns data (use curl or Postman).
  - If Postman returns data but the web app does not, check CORS and dev proxy configuration.

- Form validation errors:
  - Required fields must be filled. Follow the on-screen validation messages.

- Registration accepted but no login:
  - After successful registration, use the Login page to sign in. Confirm the backend returns `accessToken` and `user` in the login response.

#### 6. Security & Privacy Notes

- Passwords are transmitted to the backend over the API. Use HTTPS in production.
- Do not store plaintext passwords in the frontend.
- Tokens are stored in `localStorage` for persistence across refreshes; consider shorter lifetimes and refresh tokens for production.
- Admin routes are restricted — only users with the Admin role should be redirected to admin pages.

#### 7. Developer / Maintainer Tips

- Dev proxy: `frontend/src/setupProxy.js` proxies `/api` during `npm start`. Restart the dev server after edits to the proxy file.
- API base URL: can be configured via environment variable `REACT_APP_API_BASE_URL`. If not set, default may be `http://localhost:8080`.
- If clinic list becomes large, implement server-side search and change the Select to call the backend on `onSearch`.
- Update `src/api/auth.js` and `src/api/client.js` if API paths or authentication headers change.

---




### Doctor Patient Management Guide
1. **Accessing the Doctor Workstation**  
   After logging into the system with your doctor account, the system will automatically redirect you to the **Doctor Interface**, where you can view and manage all patient information assigned to you.
<img width="1075" height="1098" alt="Patient页面" src="https://github.com/user-attachments/assets/1f2fe1e6-0262-46bc-aeb1-89790f5f52f9" />

2. **Browsing and Searching Patients**  
   View and manage the list of patients assigned to you. The main page displays a **patient table** with the following columns: **Clinical ID**, **Age**, **Gender** (Female / Male), **Race**, **Medical Record Status** (Has Medical Records / Pending Records), and **Actions** (View, Edit, Delete, Report, Transfer). Use the search function to filter patients by **Min Age**, **Max Age**, **Gender**, or **Race**. Use the filter above the table to filter patients by **Medical Record Status**. Click the **Search** button to execute the search, click **Reset** to clear filter criteria.

3. **Viewing Statistics**  
   View patient statistical data at the top of the main page. **Total Patients** displays the total number of patients assigned to you. **Average Age** shows the average age of all patients. **Primary Optical Aid Distribution** pie chart shows the distribution of patients using different optical aids (none/glasses). **Family History KC Distribution** pie chart shows the distribution of patients with/without keratoconus family history. **Gender Distribution** pie chart shows male and female patient distribution. Statistics automatically update based on current filter results.

4. **Creating a New Patient**  
   Click the **Add Patient** button and fill in patient details: **Clinical Patient ID**, **Date of Birth**, **Gender** (Female / Male), and **Race**. Newly created patients are **automatically assigned to you** (the currently logged-in doctor). New patients initially have **Pending Records** status until medical record data is added, at which point the status changes to **Has Medical Records**.

5. **Viewing Patient Details**  
   Locate the target patient in the patient list and click the **View** button. The details window displays **Basic Information**: Date of birth, age, gender, race, and **Additional Information**: Creation time, last update time. In the details window, you can click the **Edit Patient** button to directly enter edit mode.

<img width="1555" height="626" alt="Paient/view" src="https://github.com/user-attachments/assets/b536e4e7-f6fa-4c23-9859-93bc9a5a75a8" />

6. **Editing Patient Information**  
   Locate the target patient and click the **Edit** button. Update patient details: you can modify date of birth, gender, race, clinical ID. **Clinical Patient ID** can be modified (if needed). Click **Save** to confirm updates. You can only edit **patients assigned to you**.

<img width="1032" height="400" alt="Paient/edit" src="https://github.com/user-attachments/assets/2580c6ea-435c-482d-9a8c-a552634e5b02" />

7. **Viewing Patient Reports**  
   In the patient list, locate the patient whose report you want to view and click the **Report** button. The system will redirect to that patient's detailed report page. The report page displays all examination records and medical data for that patient. If the patient does not yet have medical record data, the report page will be empty.

8. **Transferring Patients**  
   In the patient list, locate the patient you need to transfer and click the **Transfer** button. In the transfer window, select the **Target Doctor** and enter the **Transfer Reason**. Click **Confirm Transfer** to complete the operation. Only **patients assigned to you** can be transferred. After transfer, the patient will be removed from your patient list.

<img width="1096" height="808" alt="Paient/transfer" src="https://github.com/user-attachments/assets/d5496d6a-2887-40c6-8767-3741a8e8ec73" />

9. **Deleting Patients**  
   In the patient list, locate the patient you need to delete and click the **Delete** button. Confirm the deletion operation. The system performs a **soft delete**, and the patient will be removed from your list after deletion. You can only delete **patients assigned to you**. **Batch Delete**: You can select multiple patients (using checkboxes on the left side of the table), then click the **Delete Selected** button at the top to perform batch deletion.

10. **Exporting Patient Data**  
    In the patient list, use the checkboxes on the left side of the table to **select patients to export**. Once selected, a batch operations toolbar will appear above the table. Click the **Export Selected** button. The system will generate a CSV file containing: Patient ID, **Clinical ID**, **Date of Birth**, **Age**, **Gender**, **Race**, **Created At**. The CSV file will automatically download with the filename: `patients_export_YYYY-MM-DD.csv`.

11. **Pagination and Sorting**  
    The patient list supports **paginated display**, with a default of 10 records per page. You can use the pagination controls at the bottom of the page to: switch between page numbers, adjust the number of records per page (10, 20, 50, 100), quickly jump to a specific page number. You can click the **Age** column header to sort by age. You can click table column headers to sort (if that column supports sorting).

12. **Logging Out**  
    Click the **Logout** button in the upper right corner. Confirm the logout operation. The system will clear the session token.






### Case Data Entry User Guide

1. Open the patient management page and locate the patient who is currently visiting. Use the search and filters if needed, then click the `Report` button in that row.
2. The report view displays the patient information card at the top and the **Case Data History** section below. Review the existing records and use the plus/minus controls to adjust the zoom level when browsing historical entries.
3. To add a new record, use the input panel in **Case Data History**. You can press the `Auto Fill` button to pre-populate values based on the most recent case data. Each field enforces its configured range; if any value turns red, correct it before submitting.

4. To review or edit an existing entry, double-click the record inside **Case Data History**. This opens the editable fields in place so you can update and save the data quickly.

---


### Report Generatation User Guide
This section describes how clinicians or researchers can manage patient data and generate AI-assisted reports within the **Report Module**.
#### Overview
Users can:
- View, add, edit, and delete patient case records
- Select a model to generate analytical reports
- Download reports as PDF or view them directly online
- Reports consist of three parts: **Patient Information**, **Analysis Results**, and **Medical Records**
  
#### Step-by-Step Guide
1. **Open the Report Page**  
   Navigate to the *Report* module from the main menu. Locate the target patient using the search bar or filters, then click the **Report** button in that row to view details.
   
<img width="2108" height="1109" alt="Report_page" src="https://github.com/user-attachments/assets/0cb680c3-de2c-404e-b3c8-99dbf84abf23" />

---

2. **Add a New Case Record**  
   On the report page, scroll down to the **Case Data History** section.  
   Click the **Add Case** button to create a new record. You can use the **Auto Fill** button to pre-populate data from the latest case.  
   Each field validates the input range automatically — if a value turns red, please adjust it before submitting.
   
<img width="864" height="592" alt="add case" src="https://github.com/user-attachments/assets/a8c1a095-5dde-474c-a2b2-f4d0b01a08ed" />


<hr style="border-top: 0.5px dashed #aaa; margin: 12px 0;">


3. **Generate a Report**  
   After selecting the patient and associated model, click **Generate Report**.  
   The system will automatically produce a structured report divided into three sections:  
   - **Patient Information**  
   - **Analysis Results** (AI-based indicators and graphs)  
   - **Medical Records**  
    
<img width="917" height="161" alt="Report Generation" src="https://github.com/user-attachments/assets/aee53e56-bf51-44e0-bc3d-76f95746b883" />

---

4. **Preview and Manage Reports**  
   All generated reports will appear in the list below. Users can review, edit, or delete them as needed.
   
<img width="860" height="539" alt="Report" src="https://github.com/user-attachments/assets/d1f33476-f72c-4955-91a0-02d67f3ae190" />

---

5. **Download or Export as PDF**  
   Click the **Download** button to export the report in either web or PDF format.  
   The system supports dual options for viewing online or saving locally.
     
<img width="561" height="540" alt="download" src="https://github.com/user-attachments/assets/56099572-e7cc-4373-98f7-f00c9493c384" />

---

6. **View Final Report Layout**  
   The exported PDF contains:
   - Patient Information  
   - Analysis Results (charts, indices, and comments)  
   - Medical Records (historical case summary)
     
<img width="580" height="602" alt="Report pdf" src="https://github.com/user-attachments/assets/360ad19a-d207-4d04-91eb-50ca0d81f410" />

####  Notes
- Each report is linked to its corresponding patient record and AI model version.

- The download feature supports both **print-ready PDF** and **web view** modes.

---

### Administrator User Management
#### Admin account
``` 
account: admin@test.com
password: admin123
```
#### Admin User Guide
1. **Access the Admin Dashboard**  
    Log in with an administrator account. After successful authentication, the system automatically redirects to the Administrator Interface, where can view all registered users and clinic information.
   <img width="2962" height="1566" alt="image" src="https://github.com/user-attachments/assets/3e0249d8-7fcc-446d-bbf0-10e67a7ea6b4" />

3. **Browse and Search Users**  
    On the main page, the user table lists all accounts with their **Email, Name, Clinic, Creation Date, Last Login, Status (Active / Inactive), and Actions (Edit, Reset Password, Delete).**  
    Use the search box to find users by **name or email**, or apply filters to display users by **Clinic** or **Status (Active / Inactive)**.
   <img width="976" height="322" alt="image" src="https://github.com/user-attachments/assets/1ef147b2-20a9-4b47-a905-e52ac6187b10" />
   <img width="474" height="204" alt="image" src="https://github.com/user-attachments/assets/122780a7-a532-4838-942b-d351139430bb" />


5. **Create a New User**  
    Click the **“Create User”** button to open the creation drawer.  
    Fill in user details such as **Email, Password, First Name, Last Name, and Phone**. 
    Select the user’s clinic from the dropdown — the **Country** and **State** fields will fill automatically. 
    Click **Create** to confirm. 
    The new account will appear in the table as **Inactive** until manually activated.
   <img width="1493" height="815" alt="image" src="https://github.com/user-attachments/assets/5e1c3732-d931-4165-9f69-9ee449cfbf3c" />

7. **Edit User Information**  
    Find the target user and click the **“Edit”** button.  
    Update personal details or clinic assignment as needed (The **Email** field is fixed and cannot be changed). 
    Click **Save** to confirm updates.
   <img width="1480" height="800" alt="image" src="https://github.com/user-attachments/assets/e3c75721-9af4-4fb4-8a58-b306fad24b3d" />

9. **Reset User Password**  
    To reset a password, click **“Reset Password”** on the corresponding user row.
    Enter the new password and confirm it before saving. 
    The system validates password strength and ensures both inputs match.
   <img width="1443" height="693" alt="image" src="https://github.com/user-attachments/assets/edf81eef-7355-4274-9ca0-0a05f6cfe4cd" />

11. **Activate or Inactivate Users**  
    In the **Status** column, click the button to toggle between **Active** and **Inactive**.  
    - Inactive accounts cannot log in and will see the message: “Account is inactive. Please contact administrator for activation.”
    - Active accounts can log in normally.
   <img width="657" height="272" alt="image" src="https://github.com/user-attachments/assets/c5e597e6-1cc7-4a08-bcf9-cc8cff772dc0" />

12. **Delete (Soft Delete) Users**  
    Click **“Delete”** on a user’s row and confirm.  
    The system performs a **soft delete**, which removes login access but retains the user record in the database.
    <img width="588" height="203" alt="image" src="https://github.com/user-attachments/assets/1103c33f-7609-47c5-a55b-b8295eeaa4e6" />

14. **Manage Clinics**  
    Click **“Manage Clinics”** to open the clinic management window.  
    Use sorting and filtering to organize the list by **Country** and **State**.
    Here can **add, edit, or delete** clinics.  
    - **Add Clinic:** Enter clinic name, country, and state, then save.
    - **Edit Clinic:** Update existing details directly.
    - **Delete Clinic:** Confirm before removal.
   <img width="1011" height="571" alt="image" src="https://github.com/user-attachments/assets/b9a7594b-0097-4246-a75a-9f72b858f37e" />
   <img width="835" height="484" alt="image" src="https://github.com/user-attachments/assets/8e44600a-e522-4f13-94e5-3756124670ec" />
   <img width="986" height="568" alt="image" src="https://github.com/user-attachments/assets/3cc301ee-9729-42f8-af61-1cbe3037f309" />
   <img width="986" height="549" alt="image" src="https://github.com/user-attachments/assets/7b895c00-607e-4af2-9e1d-8d75b12c5ffb" />

15. **Logout**  
    When finished, click **“Logout”** in the upper-right corner.  
    Confirm the action to clear your session token and return to the login page securely.
