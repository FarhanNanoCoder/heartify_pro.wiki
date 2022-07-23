Welcome to the Heartify wiki!
App Screens:

###  Initial setup Phase: 1
1. UI/UX design
2. Prototyping
3. UML design
4. Splash screen
5. Intro Screens

###  Adding necessary views Phase: 2
1. Adding models
   > Record
   > RecordList

2. Utils
   > Helpers
    * getStatus(int,int)
    * getStatusColor(int,int)

3. Utils
   >Helpers
   * getRecordsFromDB(Context)
   * getRecordsFromDB(Context,List<Record>)

4. adaptors
   * RecordListAdaptor

5. interfaces
   * RecordListListeners

###  Adding necessary views Phase: 3
1. activities
   * MainActivity
     > Handling adaptor with ListView
     > Adding necessary view functions
     > Adding alert dialog xml
     > Adding alert dialog functionalities
     > 
2. activities
   * DetailsRecordActivity
     > xml and all functionalities
3. activities
   * COERecordActivity
     > xml view
     > checker functions
     > Date & Time picker dialog handlation
4. Summing up CRUD operations

###  Adding necessary views Phase: 4
1. Adding Unit Testing 
  * RecordListTest
    > testAddRecord
    > testAddRecordException
    > testGetRecords
    > testGetSortedRecords
    > testDeleteRecord
    > testUpdateRecord
2. Adding necessary classes for test
   > CustomRecyclerViewAction
   > ExtraActions

3. Adding Unit Testing 
  * RecordListTest
    > testAddRecord
    > testUpdateRecord
    > testDeleteRecord
    > testDetails
    > testIntentOpen
    > testAddRecordToDb
    > testUpdateRecordToDb
    > testDeleteRecordFromDb

1. Adding UI Testing 
  * MainActivityTest

     > Adding Recycler view adaptor
     > Putting necessary functions in ViewHolder

       *  Edit option

       *  Delete option

       *  OnClick option


2. Create/Update Record Screen
   > Adding necessary input fields with constraints
   > Adding features

       * Create

       * Update

       * Load

###  Adding Unit Testing



