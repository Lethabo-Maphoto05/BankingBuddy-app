OPSC README

Banking Buddy App

Overview
Banking Buddy is an Android budgeting and expense tracking application developed using Kotlin. The app allows users to manage their financial activities including tracking expenses, setting budgets, and analyzing spending patterns.


Features
Authentication
User registration and login system
Input validation for email, password, and phone number

Expense Management
Add expenses with:

  * Title
  * Amount
  * Category
  * Date
  * Start & End Time
  * Image attachment
  * View all saved expenses

Categories
* Dynamic category creation
* Categories stored using Room Database
* Used in dropdown (Spinner) selection

Data Visualization
* Pie chart showing:
  * Total spending per category
  * Displays total expenses

Image Support
* Attach images to expenses
* Preview image before saving
* Display image in expense list

Budget Management
* Set minimum and maximum monthly budget
* Alerts when budget exceeds limit

Filtering
* Filter expenses by date range



Architecture
The application uses:

* Room Database (SQLite)** for data persistence
* DAO Pattern** for database operations
* Activities-based architecture**



Technologies Used

* Kotlin
* Android SDK
* Room Persistence Library
* MPAndroidChart
* Material UI Components



Project Structure

com.example.bankingbuddy
database:
* Expense.kt
* Category.kt
* Budget.kt
* AppDao.kt
* AppDatabase.kt
* DB.kt

activities:
* LoginActivity
* RegisterActivity
* Homepage
* AddExpenseActivityngsActivity




How to Run the App

1. Open project in Android Studio
2. Sync Gradle
3. Connect emulator or Android device
4. Click "Run"



How to Build APK

1. Go to:
   Build > Build APK(s)
   
2. Wait for build to complete
3. Click: "Locate"
  
4. APK will be found in:
   app/build/outputs/apk/debug/app-debug.apk
   


Future Improvements

* Cloud backup (Firebase)
* Notifications for budget alerts
SpendingsActivity
SavingsActivity
* Monthly trend graphs
* Dark mode support


Author
Developed by: [Group 04]