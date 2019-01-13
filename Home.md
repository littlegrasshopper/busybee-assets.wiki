<div align="center">
<img alt="busybee-logo" src="https://github.com/littlegrasshopper/busybee-assets/blob/master/ic_launcher_bb_blue_web_hi_res_512.png" width="200" height="200" />
</div>

Welcome to the BusyBee wiki!

BusyBee is an Android to-do list app written in Java for the final capstone project of the Udacity Android Developer Nanodegree Program. The app allows the user to:

* Create to-do items and choose from a set of pre-defined categories.
* Assign a due date and time.
* Specify a location related to the item.
* Specify a URL related to the item.
* Search on the description of the item.
* Filter items by category.
* Update, delete and mark items as completed.
* Share an item via social media or email.
* Authenticate by registering and signing in using email/password.
* View top four to-do items in the resizeable homescreen list widget.

## Demo Clip
[![BusyBee Video Demo](https://img.youtube.com/vi/flDg6UJyAoU/0.jpg)](http://www.youtube.com/watch?v=flDg6UJyAoU)

## UI Flows
### Authentication
| Sign in - Enter Email  | Sign in - Enter Password  | Sign Out | Register - New User |
| :------------: |:---------------:|:---------------:|:---------------:|
| ![sign-in](https://github.com/littlegrasshopper/busybee-assets/blob/master/BusyBee_SignIn.png)| ![sign-in-email](https://github.com/littlegrasshopper/busybee-assets/blob/master/BusyBee_SignInPassword.png) | ![sign-out](https://github.com/littlegrasshopper/busybee-assets/blob/master/BusyBee_SignedOut.png) |![sign-up](https://github.com/littlegrasshopper/busybee-assets/blob/master/BusyBee_SignUp.png) 

### Initial Screen
| No items added yet |
| :------------: |
| <img src="https://github.com/littlegrasshopper/busybee-assets/blob/master/busybee_homescreen_initial.png" alt="no items" width="450" height="850" /> |

### Add an item
| Click on FAB icon to add an item  | Fill in the details, click check icon to save  | Item added to list |
| :------------: |:---------------:|:---------------:|
|![add-item](https://github.com/littlegrasshopper/busybee-assets/blob/master/BusyBee_AddItem.png)|![add-item-filled](https://github.com/littlegrasshopper/busybee-assets/blob/master/BusyBee_AddItem_filled.png)|![item-list](https://github.com/littlegrasshopper/busybee-assets/blob/master/BusyBee_ItemList.png)|

### Show items
| Show Items | Show Items Rotated | 
| :------------: |:---------------:|
|![add-more](https://github.com/littlegrasshopper/busybee-assets/blob/master/BusyBee_ItemList_more.png)  |![item-list-rotated](https://github.com/littlegrasshopper/busybee-assets/blob/master/BusyBee_ItemList_Rotated.png)|

### Edit an item
| Edit Item | Edit Item Date Picker | Edit Item Time Picker |
| :------------: |:---------------:| :---------------:|
| ![edit-item](https://github.com/littlegrasshopper/busybee-assets/blob/master/BusyBee_EditItem.png)| ![edit-item-date-picker](https://github.com/littlegrasshopper/busybee-assets/blob/master/BusyBee_EditItem_DatePicker.png)| ![edit-item-time-picker](https://github.com/littlegrasshopper/busybee-assets/blob/master/BusyBee_EditItem_TimePicker.png)|

### Search for an item
| Initiate Search | Found Match |
| :------------: |:---------------:|
|![initiate-search](https://github.com/littlegrasshopper/busybee-assets/blob/master/BusyBee_Search.png)| ![search-match](https://github.com/littlegrasshopper/busybee-assets/blob/master/BusyBee_SearchMatch.png)|

### Filter items
| Filter Categories  | Filter by Work |
| :------------: |:---------------:|
|![show-filter](https://github.com/littlegrasshopper/busybee-assets/blob/master/BusyBee_ItemList_Filter.png) |![filter-work](https://github.com/littlegrasshopper/busybee-assets/blob/master/BusyBee_ItemList_filter_work.png)|

### Mark an item completed
| Toast Shown | Filter by Completed |
| :------------: | :---------------:|
|![toast shown](https://github.com/littlegrasshopper/busybee-assets/blob/master/BusyBee_ItemCompletedToast.png) |![filter-completed](https://github.com/littlegrasshopper/busybee-assets/blob/master/BusyBee_CompletedFilter.png) |

### Share an item
| Share Button | Share Action | Share Dialog (smileys for privacy) |
| :------------: |:---------------:| :---------------:|
| ![share button](https://github.com/littlegrasshopper/busybee-assets/blob/master/BusyBee_ShareButton.png)| ![share action](https://github.com/littlegrasshopper/busybee-assets/blob/master/BusyBee_ShareButton2.png)| ![share dialog](https://github.com/littlegrasshopper/busybee-assets/blob/master/BusyBee_ShareDialog.png)|

### AppWidget
| AppWidget  |
| :------------: |
| <img src="https://github.com/littlegrasshopper/busybee-assets/blob/master/BusyBee_AppWidget_Clean.png" alt="app-widget" width="450" height="850"> |

### Overdue Items Shown in Red
| Items List  | In AppWidget |
| :------------: |:---------------:|
|![items-overdue](https://github.com/littlegrasshopper/busybee-assets/blob/master/BusyBee_ItemList_pastdue.png)|![app-widget-overdue](https://github.com/littlegrasshopper/busybee-assets/blob/master/BusyBee_AppWidget_pastdue.png)|

## UI Components and Features
* ItemListActivity (main screen)
   * The main screen consists of the AppBar, RecyclerView, SearchView (collapsible), Spinner, Profile and FAB widgets.
* ItemDetailActivity/ItemDetailFragment (detail screen)
   * The detail screen consists of a CollapsingToolbar, Spinner, DatePickerDialog, TimePickerDialog widgets.
* BusyBeeWidgetProvider/BusyBeeWidgetService/ListViewWidgetService
   * The AppWidget has a ListView containing a list of four to-do items.
* Transitions
   * An activity transition is shown when navigating from the main to the detail screen.
   * A shared element transition is implemented for the title of the to-do item. 
* Toast Messages
   * A toast confirmation message is shown when an item is deleted or marked as completed.

## Design
### Master/Detail Layout
The BusyBee UI follows the master/detail paradigm. The master activity displays a list of to-do items, and the detail activity contains additional information about a to-do item. On a smartphone, the detail screen is displayed after an item is selected from the main screen. On a tablet, the detail screen is displayed side-by-side, to the right of the main screen.

### MVVM Architecture
BusyBee is based on the Model-View-ViewModel (MVVM) architecture for the presentation layer and implements a Reactive UI with MutableLiveData and Transformations. It uses Room persistence library, ViewModel for caching, and a Repository mediator for the data sources. 

### Data Persistence/Caching
   * The list of to-do items are cached in the ToDoItemAdapter and the items automatically updates and redisplays when the items in the database change.
   * Automatic update of data is done through LiveData and the data observer in the ItemListActivity.
   * The ViewModels interact with ToDoItemRepository to access LiveData without exposing the details of data retrieval/storage.
   * App stores data locally using Room DB, abstraction/persistence layer over SQLite DB.
   * The ToDoItemRepository manages data source and in particular, the Room database layer on top of the SQLite database.
   * Short duration, on demand requests (insert, update, delete) are performed using AsyncTask.

### Database Schema and Entity Objects
The to-do items are persisted in a local SQLite database table called **todo_items**. The columns of table are:
   * id: string (autogenerated)
   * title: string
   * due_date: date (or string)
   * due_time: time (or string)
   * category: string
   * url: string
   * location: string
   * status: string (true if completed, false if still open)

The data access object **ToDoItemDao** maps method calls to database queries and **ToDoItem** is the entity class for objects in the database.

Here is a snapshot of the table with rows of test data:

<img src="https://github.com/littlegrasshopper/busybee-assets/blob/master/BusyBee_todo_items_table.png" width="1400" height="240">


### Core App Quality Guidelines
   * Navigation - The app supports standard system Back button navigation and pressing the Home button takes the user to the Home screen of the device.
   * Save - The Check icon used for saving edits in the detail screen is in line with Material Guidelines.
   * User/App State - The app correctly preserves the state of the UI upon rotation of the device. Text input and scroll positions are retained. When the app is relaunched, the app restores the state from it left off. 
   * Configuration Changes - The SearchView state (collapsible) and the search query are saved and restored during a configuration change. There are four states of the Search functionality:
      * Search icon clicked, searchview is shown, search string not entered
      * Search icon clicked, searchview is shown, search string is typed in
      * Search icon clicked, searchview is shown, search string is typed in, and entered
      * Search icon clicked, searchview is shown, search string is typed in, and entered, and cleared

### Firebase Services
#### User Authentication
BusyBee uses [FirebaseUI Auth](https://github.com/firebase/FirebaseUI-Android) drop-in UI components for registering and signing in users with email address/password and Google Sign-In. FirebaseUI Auth is an open-source library built on top of [Google Firebase Authentication SDK](https://firebase.google.com/docs/auth) and integrates with [Smart Lock for Passwords](https://developers.google.com/identity/smartlock-passwords/android/) allowing users to automatically sign in to the app using the credentials they have saved. The `FirebaseAuth` instance is created in the `onCreate` of the main activity:
```        // Obtain the FirebaseAuth instance
        mAuth = FirebaseAuth.getInstance();
        mAuthStateListener = new FirebaseAuth.AuthStateListener() {
            @Override
            public void onAuthStateChanged(@NonNull FirebaseAuth firebaseAuth) {
                user = firebaseAuth.getCurrentUser();
                if (user == null) {
                    /* user is signed out */
                    signIn();
                }
            }
        };
```
Once the user has signed in, the user info can be seen in the profile menu in the toolbar:

<img src="https://github.com/littlegrasshopper/busybee-assets/blob/master/BusyBee_Profile.png" alt="profile" width="300" height="600" />

#### Analytics
Firebase Analytics is used to track click and page view counts in BusyBee. The FireBaseAnalytics instance is created in the `onCreate` of the main activity:
```
        // Obtain the FirebaseAnalytics instance
        mFirebaseAnalytics = FirebaseAnalytics.getInstance(this);
```
The following events are tracked under the `select_content` event:
```
    public static final String FA_CLICK_ITEM = "Click_Item";
    public static final String FA_CREATE_ITEM = "Create_New_Item";
    public static final String FA_EDIT_ITEM = "Edit_Existing_Item";
    public static final String FA_ADD_ITEM = "Save_New_Item";
    public static final String FA_UPDATE_ITEM = "Save_Existing_Item";
```
A snapshot of BusyBee dashboard is as follows:

<img src="https://github.com/littlegrasshopper/busybee-assets/blob/master/BusyBee_FirebaseDashboard.png" width="800" height="500" />

This is a sample screenshot of the Firebase events for BusyBee:

 <img src="https://github.com/littlegrasshopper/busybee-assets/blob/master/BusyBee_FirebaseEvents.png" width="800" height="500" />

### Sharing
Sharing is supported with an intent and a chooser dialog. The shared content is as follows:
```
A BusyBee to-do item has been shared with you!
Check Firebase analytics are working
Due Date: Sun, Sep 23, 2018
Due Time: 5:25 PM
```

### Material Design
   * Activities use AppCompatActivity and base theme uses colorPrimary, colorPrimaryDark and colorAccent.
   * AppBar and Collapsing Toolbar
   * Custom ThemeOverlay is applied to the list activity Toolbar to affect the SearchView cursor color.
   * Custom app icon was generated using https://romannurik.github.io/AndroidAssetStudio/

### AppWidget
 Displays the app icon and the app name.
   * Default size is 3x2 and displays a maximum of four items.
   * Clicking on icon and titlebar takes user to the item list screen.
   * Clicking on individual items takes user to the detail screen of that item.
   * Updates are driven by the changes to the LiveData observer callback in the main activity list.

### Notifications 
Work in progress.
Daily notifications are sent with the list of items due that day. 

### Accessibility
Accessibility testing was performed using the Accessibility Scanner app. 
The basic accessibility requirements such as adding content descriptions for images, increasing touch target size to a minimum of 48dp were completed for the detail screen. On the main screen, the color contrast and some touch targets still require adjustments. This will be completed prior to release to the Play Store. 

### Internationalization
All strings are located in the **string.xml** resource file. To support RTL languages (e.g. Arabic), attributes in the layout files utilize 'start/end' instead of 'left/right'.  

### Testing
Expresso instrumented tests were created to test signing in, creating an item, updating it, deleting it and signing out. Because the FirebaseAuth UI currently doesn't support Google SmartLock well, the feature had to be disabled under debug mode. 

### Future Enhancements
The following features are suggested for future enhancements:
   * Notifications or reminders based on due date.
   * Sort items by due date.
   * Add icon to bring up browser for URL field.
   * Add icon to bring up maps for location field.
   * Display open items by category.
   * Quick Add allows quick task creation (stretch goal).
   * Upload/take an image pertaining to task (stretch goal).

## Appendix
### Challenges
1. Passing Parcelable objects from AppWidgetProvider to RemoveViewsService/RemoteViewsFactory so data will be displayed in the ListView in the AppWidget. Error "Problem loading widget" kept showing up. Solution was to put the Parcelable in a Bundle first, and then send the Bundle as an extra in the intent.
2. Restoring SearchView state on configuration changes.
3. Adding a 'label' feature within the profile/sign-in popup menu. Non-clickable menus are not supported, so a 'disabled' state was set on the menu instead. The proper way to fix is to create a custom view.
### Acknowledgements