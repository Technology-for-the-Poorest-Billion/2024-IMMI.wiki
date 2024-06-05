<h1 align="center">
  Technical Output
</h1>

Throughout the project, I mainly focused on implementing the **cycle prediction algorithm**, **creating a diary page** for users to record their states, and **producing a simple data page** for user input visualization. After completion of the backend tasks, I was also involved in user interface design to perfect our deliverables. Looking back, most of our main objectives were fulfilled and I have tried my best to consider different modes of user behavior. Although not all expectations were reached, this process of building an app from scratch was very informative. <br />
*Barry (bg432) supplied me with the data access and storage methods, and we collaborated on the logic of the "recordEntry" function used on the home page.*
<br />

<h2 align="center">
  User Input and Prediction Algorithm
</h2>

This image illustrates the basic logic of cycle prediction. We define the start of an iteration as the generation of a cycle length prediction. That value is then stored in IndexDB for future access. Whenever a user requests to record a new start date, format, as well as logic checking, are first performed. If the entry is valid, previous entries are read from storage. Because the previous cycle length is only a prediction, the current recorded start date is used to be subtracted by the previous cycle's start date thus obtaining the true length of the previous cycle. This true value replaces the previous predicted value, completing an iteration and enabling the next prediction to be computed with true values.

<p align="center">
  <img width="900" src="https://github.com/Technology-for-the-Poorest-Billion/2024-IMMI/assets/98086762/32d1a4fd-acfb-4bd8-a48c-380a0d8ede48">
</p>

The code snippet below is the core of the [prediction algorithm](https://github.com/Technology-for-the-Poorest-Billion/2024-IMMI/blob/main/web_app/lib/prediction.dart), this is used whenever a user wants to record a new entry but only after input checks are passed.

```dart
class CyclePredictor {

  // Prediction Algorithm Configurations
  static const int maxCycleLength = 99;
  static const int defaultCycleLength = 28;
  static const int ...

  // Current Prediction Method
  int movingAverage(List<int> pastData) {
    if (number of saved cycle lengths < window size) => average of pastData;
    else {
        // Otherwise, retrieve the 3 latest lengths of pastData
        List<int> windowedList = pastData.sublist(3 latest entries);
        return average of the entries in the window;
    }
  }

  // Method Used for Cycle Length Prediction
  int predictLength(List<int> pastCycleLengths) {
    if (no data have been recoded yet) => defaultCycleLength;

    else {
        if(prediciton method == 'ma') => use movingAvergae;
        // Allows for adding more powerful prediction methods
        else => nothing
    }
  }

  // Method for Checking Whether the User is in the Fertile Period (not used)
  bool fertilityCheck(List pastCycleStartDates) {
    int dayInCycle = number of days into since the start date;
    if(the dayInCycle is within the fertile window) => fertile;
    else => not fertile;
  }
}
```
As explained above, predictions are only made when the user entry is valid, this requires checking using the code below. This is why it is important to think from the user's perspective, and I managed to develop this skill through this process. We observed that there are 2 main types of logic errors: repetition and preceding error.

1. Repetition error: more than 1 records are made on the same day, this could be the result of an accident or an attempt to replace the last erroneous input.
2. Preceding error: the recorded cycle_start_date precedes the previous cycle_start_date, this could be caused by negligence during input.

To rectify these logic errors, I used pop-up dialog boxes to provide users with options: selection/cancel/persist. The boxes are shown in the images below:

<p align="center">
  <img width="350" alt="repbox" src="https://github.com/Technology-for-the-Poorest-Billion/2024-IMMI/assets/98086762/49c455dc-1aa1-41c9-b11e-885f0c5ab22c">
  <img width="340" alt="prebox" src="https://github.com/Technology-for-the-Poorest-Billion/2024-IMMI/assets/98086762/be4c24a5-2dab-4f32-a582-efeeeff7d8e1" hspace=30>
</p>

I created a checkEntry method within the class that sets the state for the [home page](https://github.com/Technology-for-the-Poorest-Billion/2024-IMMI/blob/main/web_app/lib/home_page.dart), where the "record" button is located. This method is called whenever the button is pressed. <br />

```dart
void recordEntry(DateTime cycleStartDate, DateTime entryDate) async {
  // Initializing the predictor
  var predictor = CyclePredictor();

  // Load data
  CycleData cycleData = retrieved data from IndexDB;
  // Split the data into cycle lengths, start dates of each cycle, and the dates that the button is pressed
  List<int> pastCycleLengths = cycleData.cycleLengths;
  List<String> pastCycleStartDates = cycleData.startDates;
  List<String> pastEntryDates = cycleData.entryDates;

  // Repetition and Preceding Error Checking
  // First Ckeck for Repetition
  if (same entryDate is in past cycleData) {
    // Show a dialog to confirm the change of the start date
    final overrideStartDate = await repetitionDialog(pastCycleStartDates.last, CycleDataUtils.dateToString(cycleStartDate));
      
  if (no actions are performed on the dialog box) => nothing;

  if (the user chose to replace the last entry) {
    // Delete the Last Entry
    await CycleDataUtils.deleteLastEntry();
    pastCycleLengths.removeLast();
    pastCycleStartDates.removeLast();
    pastEntryDates.removeLast();
  }
  // the user decided to keep the last entry
  else => nothing;
    
  // Now Check for Preceding Error (this error can only be triggered when past data exists)
  if(past data exists) {
    // Initialize Error Counter to Prevent Infinite Loop
    int precedingCounter = 0;
    // Check Whether Input Date is Valid (e.g. June 31 does not exist)
    bool invalidDate = false;
    while(the entered start date precedes the previous start date or when the date entered is invalid) {
      if (error counter reached maximum) => reject this input;
      final correctedStartDate = await precedingDialog(pastCycleStartDates.last, CycleDataUtils.dateToString(cycleStartDate));
      if (no actions are performed on the dialog box) => nothing;

      invalidDate = attempt to convert date to DateTime type;
      if(date is invalid){
        increment precedingCounter;
        go to the next iteration;
      }
      cycleStartDate = date from the dialog box;
      increment precedingCounter (error counter);
    }
  }

  // Update Data 
  CycleDataUtils.updateCycleData(cycleStartDate, pastCycleStartDates, pastEntryDates);
  cycleData = await CycleDataUtils.loadData();
  pastCycleLengths = cycleData.cycleLengths;

  //Predict New Cycle Length
  int predLength = predictor.predictLength(pastCycleLengths);

  // Save the New Data
  await CycleDataUtils.writeCycleData(entryKey, newEntry);
  // Prompt User that Recording is Successful
  ScaffoldMessenger.of(context).showSnackBar(
    SnackBar(content: Text('Date recorded successfully!'))
  );
}
```
<br />

<h2 align="center">
  Personal Diary
</h2>

Our [diary page](https://github.com/Technology-for-the-Poorest-Billion/2024-IMMI/blob/main/web_app/lib/new_diary_page.dart) is intended to give our users a chance to make this app personal. This task is split into the diary main screen for displaying existing diaries and an add diary page. From left to right, the images below depict the diary display template, the diary main page, and the add diary page.

<p align="left">
  <img width="400" alt="itemnote" src="https://github.com/Technology-for-the-Poorest-Billion/2024-IMMI/assets/98086762/b4a0a064-ba5c-4345-b9d7-9be6ba5146b9">
  <img width="650" alt="diary" src="https://github.com/Technology-for-the-Poorest-Billion/2024-IMMI/assets/98086762/78483cf6-05d8-41b5-b227-7862cfa02324" haspace=20>
</p>

We can observe that there are 3 items that need to be included in each entry: title, main content, and the date of the diary. The date is vital not only for display but also used as the key when each entry is stored in IndexDB like recorded cycle dates. To begin with, we need to define a format for storing a diary variable. 

```dart
class Note {
  String title, description;
  DateTime notedate;

  Note({
    required this.title,
    required this.description,
    required this.notedate
  });

  Map<String, dynamic> toMap() {
    return {
      'title': title,
      'description': description,
      'notedate': notedate.toString()
    };
  }
}
```

After defining the variable, we build a template "ItemNote" for displaying each diary entry. The template consists of the date, title, and part of the main content. Since each entry should be allowed to be modified, I used "GestureDetector()" such that each entry opens "onTap". The "DateFormat" package is used to convert the retrieved entry date to a pleasing viewing format. We also used "TextOverflow.ellipsis" to convert any text that exceeds the display region to ellipses.

```dart
class ItemNote extends StatelessWidget {
  final Note note;
  const ItemNote({super.key, required this.note});

  @override
  Widget build(BuildContext context) {
    return GestureDetector(
      // Detecting User Tap to View/Modify Diary Entry
      onTap: () {
        // Open Entry Page
        Navigator.push(context, MaterialPageRoute(builder: (_) => AddNoteScreen(note: note)));
      },
      // Template for Diary
      child: Container(
        margin: const EdgeInsets.symmetric(vertical: 10),
        child: Row(
          children: [
            Container(
              padding: const EdgeInsets.symmetric(horizontal: 15, vertical:5),
              decoration: BoxDecoration(
                // the shape that encapsulates the date
              ),
              child: Column(
                children: [
                  Text(
                    // Month of Entry Date
                    DateFormat(DateFormat.ABBR_MONTH).format(note.notedate),
                    ...
                  ),
                  const SizedBox(height: 3),
                  Text(
                    // Day of Entry Date
                    DateFormat(DateFormat.DAY).format(note.notedate),
                    ...
                  )),
                  const SizedBox(height: 3),
                  Text(
                    // Year of Entry Date
                    note.notedate.year.toString(),
                    ...
                  )
                ],
              ),
            ),
            const SizedBox(width: 15),
            Expanded(
              child: Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  Text(
                    // Title of Entry
                    note.title,
                    ...
                    maxLines: 1,
                    overflow: TextOverflow.ellipsis,
                  ),
                  Text(
                    // Content of Entry
                    note.description,
                    ...
                  ),
                ],
              ),
            ),
          ],
        ),
      ),
    );
  }
}
```

Now that the template is constructed, the next step is to add a page that is used to create diary entries. We define this class as "AddNoteScreen". This screen consists of 2 buttons (delete entry and save) and 2 text fields (title and description). The delete icon only appears if this is a new entry, "onPressed", the user is prompted whether they are certain to delete this entry. The controllers used in this class are used to acquire and load the user input in the title and description/content text fields.

```dart
class _AddNoteScreenState extends State<AddNoteScreen> {
  // Initializing Text Controllers
  final _title = TextEditingController();
  final _description = TextEditingController();

  ...

  // Building the Structure of the Screen
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('Diary Entry'),
        actions: [
          if this is not a new note, display delete button: IconButton(
            onPressed: () {
              // Double Check when Deleting an Entry
              showDialog(context: context, builder: (context) => AlertDialog(
                content: const Text('Delete this diary?'),
                actions: [
                  TextButton(
                    onPressed: () {
                      Navigator.pop(context);
                    },
                    child: const Text('No')
                  ),
                  TextButton(
                    onPressed: () {
                      // Close Screen and Delete Data
                      ...
                      _deleteNote();
                      ...
                    },
                    child: const Text('Yes')
                  )
                ],
              ));
            }, 
            icon: const Icon(Icons.delete_outline),
          ): const SizedBox(),
          // Button for Saving Entry
          IconButton(
            onPressed: () {
              widget.note == null?_addNote(): _updateNote();
              // Navigator.of(context).pop();
            }, 
            icon: const Icon(Icons.done),
            )
        ],
        ...
      ),
      body: Padding(
        padding: const EdgeInsets.all(15),
        child: Column(
          children: [
            // Title TextField
            TextField(
              controller: _title,
              ...
            ),
            const SizedBox(height: 15),
            Expanded(
              // Description/Content TextField
              child: TextField(
                controller: _description,
                ...
                ),
                ...
              ),
            ),
          ],
        ),
      ),
    );
  }
```

Lastly, we bring together the template and the screen for adding diary. The diary main screen uses "FutureBuilder" to load any existing diaries and display them on the screen using the "ItemNote" template. We also add a scroll controller such that if the number of entries overflow in the screen, they can be viewed via scrolling. The "addNoteScreen" is triggered by the + icon if the user wants to create a new entry or by clicking on existing entries if they want to modify it ("GestureDectector explained above").

```dart
class _DiaryPageState extends State<DiaryPage> {
  // Initializing the Scroll Controller
  ScrollController diaryScrollController = ScrollController();

  ...

  // Structure of the Diary Main Screen
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        ...
        actions: [
          // Refresh Button
          IconButton(
            onPressed: () {
              setState(() {});
            },
            icon: const Icon(Icons.refresh))
        ],
      ),
      body: FutureBuilder(
        future: DiaryDataUtils.getAllNotes(),  // Method for Getting Data
        builder: (context, snapshot) {
          if (retrieved data) {
            if (retrieved data is none) => show "Empty" on screen
            // Otherwise if retrieved data is not none
            return ListView(
              controller: diaryScrollController,
              ...
              children: [
                // Construct a Template for Each Diary Stored
                for(var note in snapshot.data!)
                  ItemNote(note: note)
              ],
            );
          }
          ...
        },
      ),
      // + Icon for Creating a New DIary
      floatingActionButton: FloatingActionButton(
        ...
        child: const Icon(Icons.add),
        onPressed: () {
          // Opens the addNoteScreen
          Navigator.push(context, MaterialPageRoute(builder: (_) => const AddNoteScreen()));
        }
      ),
    );
  }
}
```

<br />

<h2 align="center">
  Data Page
</h2>

The [data page](https://github.com/Technology-for-the-Poorest-Billion/2024-IMMI/blob/main/web_app/lib/data_page.dart) is used for visualizing all the data used for prediction in a table format. It also consists of 2 buttons: clear all and refresh. "Clear All" creates a clean sweep of the recorded data, essentially resetting the entire app to its original state.

<p align="center">
  <img width="500" alt="data_page" src="https://github.com/Technology-for-the-Poorest-Billion/2024-IMMI/assets/98086762/6a8b9938-adc6-46d1-8ee4-5b77be534889">
</p>

Similar to defining a variable for a diary entry, we define the "TableCycleData" variable for each row of data to be shown in our table.

```dart
class TableCycleData {
  String entryDate, cycleStartDate, cycleLength;

  TableCycleData({
    required this.entryDate,
    required this.cycleStartDate,
    required this.cycleLength
  });
}
```

We could then pass this variable into a custom table with 3 columns "Entry Date", "Cycle Start Date", and "Cycle Length". Each then correspond to an attribute of our custom variable.

```dart
class DataClass extends StatelessWidget {
  final List<TableCycleData> dataList;
  ...

  @override
  Widget build(BuildContext context) {
    return SingleChildScrollView(
      // Using a Scroll to Prevent Overflow
      scrollDirection: Axis.vertical,
      // using FittedBox for fitting the complete table on screen horizontally.
      child: FittedBox(
        child: DataTable(
        ...
        // Data Columns Required
        columns: const [
          DataColumn(
            label: Text(
            "Entry Date",
            ...
          )),
          DataColumn(
            label: Text(
            "Cycle Start Date",
            ...
          )),
          DataColumn(
            label: Text(
            "Cycle Length",
            ...
          )),
        ],
        // Main logic and code for getting data and showing it in table rows.
        rows: dataList.map(
          // Mapping each rows with datalist data
          (data) => DataRow(
            cells: [
              DataCell(
                Text(
                  data.entryDate,
                  ...
              )),
              DataCell(Text(
                data.cycleStartDate,
                ...
              )),
              DataCell(
                Text(
                  data.cycleLength,
                  ...
              )),
            ]
          )
        )
      ...
    )));
  }
}
```

We build the table in the same way as diary entries using "FutureBuilding" within the "DataPage" stateful widget, all recorded cycle data will be displayed from earlier to later entries from top to bottom. The "SingleChildScrollView" method in "DataClass" shown above already guarantees that data will not overflow in the bottom of the page.

```dart
class _DataPageState extends State<DataPage> {

  ...

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        ...
        actions: [
          // Button that Clears All Data
          TextButton(
            onPressed: () {
              // Ask the User to Confirm Delete
              showDialog(context: context, builder: (context) => AlertDialog(
                content: const Text('Clear all data?'),
                actions: [
                  TextButton(
                    onPressed: () {
                      // Close Window
                      Navigator.pop(context);
                    },
                    child: const Text('No')
                  ),
                  TextButton(
                    onPressed: () {
                      ...
                      // Close Window and Delete
                      CycleDataUtils.deleteAllEntry();
                      ...
                      );
                    },
                    child: const Text('Yes')
                  )
                ],
              ));
            }, 
            child: Text('Clear All', style: TextStyle(fontSize: 16.0, color: Colors.black)),
          ),
          // Refresh Button
          IconButton(
            onPressed: () {
              setState(() {});
            },
            icon: const Icon(Icons.refresh))
        ],
      ),
      // COnstructing the Table
      body: Container(
        child:Column(
          children: [
            SizedBox(height: 15),
            Row(
              mainAxisAlignment: MainAxisAlignment.center, //Center Column contents vertically,
              crossAxisAlignment: CrossAxisAlignment.center, //Center Column contents horizontally,
              children: [
                FutureBuilder<List<TableCycleData>>(
                  future: CycleDataUtils.getAllCycleData(),  // Retrieve Cycle Data
                  builder: (BuildContext context, AsyncSnapshot<List<TableCycleData>> snapshot) {
                    if (data does not exist) => show "Empty"
                    else {
                      // return data if it exists
                      return Container(
                          ...
                          // Call our Table
                          child: DataClass(dataList: snapshot.data as List<TableCycleData>));
                    }
                  }
                )
              ]
            )
          ],
        ),
      ),
    );
  }
}
```
