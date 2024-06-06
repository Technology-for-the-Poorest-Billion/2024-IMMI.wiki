# Technical Output

Throughout the project, my focus was on building the framework, designing the frontend and backend for the Homepage, and most importantly, enabling local data storage across the Homepage, DiaryPage, and DataPage. Additionally, I implemented small functions such as enabling dark mode.

The entire software development was based on the Dart language using Flutter. As the team lacked experience in software design and development, we utilized GPT to help us build the initial framework and data storage method. The GPT log is stored in the final folder of the repository.

Below, I will explain my technical output in terms of frontend and backend development.

## Frontend Development

### Framework

The framework was developed from scratch with the help of GPT. Inspired by the requirements from IMMI and our technical objectives, we decided to have five subpages for the software, each fulfilling a specific function. The software includes a tab selection bar at the bottom, which comprises the following pages:

- **DataPage**: Visualizes the cycle data stored on the device and previous predictions.
- **DiaryPage**: Allows users to keep diaries.
- **HomePage**: Displays a calendar showing predictions of cycle start dates and fertile windows.
- **InfoPage**: Provides users with useful information on the period cycle.
- **SettingPage**: Contains settings for the page, such as appearance and language.

To create a navigation bar at the bottom, we included the following code in our `main.dart` file:
```dart
List<Widget> _widgetOptions = <Widget>[
  DataPage(),
  DiaryPage(),
  HomePage(),
  InfoPage(),
  SettingPage(onLocaleChange: _setLocale),
];
```
and 
```dart
bottomNavigationBar: BottomNavigationBar(
  items: const <BottomNavigationBarItem>[
    BottomNavigationBarItem(
      icon: Icon(Icons.analytics),
      label: 'Data',
    ),
    BottomNavigationBarItem(
      icon: Icon(Icons.book),
      label: 'Diary',
    ),
    BottomNavigationBarItem(
      icon: Icon(Icons.home),
      label: 'Home',
    ),
    BottomNavigationBarItem(
      icon: Icon(Icons.info),
      label: 'Info',
    ),
    BottomNavigationBarItem(
      icon: Icon(Icons.settings),
      label: 'Setting',
    ),
  ],
  currentIndex: _selectedIndex,
  selectedItemColor: Colors.pink,
  unselectedItemColor: Colors.grey,
  onTap: _onItemTapped,
  type: BottomNavigationBarType.fixed,
),
```
After establishing the basic framework, each team member could work on their tasks and subpages interdependently.

### HomePage

The Home Page is the main user interface of our web-based application. On the homepage, a three-month calendar is shown in the middle that can visualize the previous cycle data and future predictions. An example is shown in the figure below. 

<img width="1797" alt="FIgure_1" src="https://github.com/Technology-for-the-Poorest-Billion/2024-IMMI/assets/133856676/2484b149-bf55-4fd1-aaef-6ebbf8fb190c">

#### Guide for Use

Above the calendar, there is an input block where the user can enter the current day of the cycle, with the corresponding cycle start date shown at the top. A reset button on the left allows the user to reset the current day of the cycle back to today. The record button on the right is for recording the data.

At the top bar, there are two icons representing refresh and jump to today. Once either input or removal has changed the data, the user must click the refresh button to visualize the changes on the calendar. This functionality could be automated in future updates.

#### Calendar

As mentioned above, the calendar spans three months. Here is an example of how it looks with previous cycle data and predictions. 

<img width="1798" alt="Figure_2" src="https://github.com/Technology-for-the-Poorest-Billion/2024-IMMI/assets/133856676/1d5daba4-6fd6-493d-a2e3-8dc976171c96">

The green dots represent previous cycle start dates, with days 8 to 18 as the fertile window shaded in yellow. The blue dot indicates today. The purple dot marks the next predicted cycle start date, and the red dots denote the predicted fertile window.

Here are the codes to achieve some key functions.

Three calendar views:
```dart
child: Row(
  children: [
    buildCalendarWithLabel(DateTime(_focusedDay.year, _focusedDay.month - 1, 1), textColor, calendarBackgroundColor[0]),
    buildCalendarWithLabel(_focusedDay, textColor, calendarBackgroundColor[1]),
    buildCalendarWithLabel(DateTime(_focusedDay.year, _focusedDay.month + 1, 1), textColor, calendarBackgroundColor[2]),
  ],
),
```
Colour selection:
```dart
var todayColor = isDarkMode ? Color(0xFF82B1FF) : Colors.blue[200];
var selectedColor = isDarkMode ? Color(0xFF424242) : Colors.blue;
var cycleColor = isDarkMode ? Color(0xFF69F0AE) : Colors.green;
var previousFertileColor = isDarkMode ? Color(0xFFFFAB91) : Colors.orange[200]; // Color for previous cycles' fertile window
var predictionColor = isDarkMode ? Color(0xFFB39DDB) : Colors.deepPurple[200]; // Prediction color
var fertileColor = isDarkMode ? Color(0xFFFF5252) : Colors.red;
```
Example of markers:
```dart
// Check for cycle start dates and mark them
if (hasData && snapshot.data!.startDates.contains(DateFormat('yyyy-MM-dd').format(day))) {
  return Container(
    decoration: BoxDecoration(
      color: cycleColor,
      shape: BoxShape.circle,
      ),
      alignment: Alignment.center,
      padding: EdgeInsets.all(5),
      child: Text(
      day.day.toString(),
      style: TextStyle(color: Colors.white),
    ),
  );
}
```

#### Buttons

##### Input

The input block includes a text box with plus and minus signs. Users can input any number of days, with the default being Day 1 (today). The input cycle start date is calculated using the code below:
```dart
// Calculate the start date of the cycle
DateTime startDateOfCycle = DateTime(_today.year, _today.month, _today.day).subtract(Duration(days: _currentDay - 1));
```

##### Jump to today
This button allows users to quickly focus on today's date. For instance, if users are viewing previous months, they can use this button to return to the current date.

##### Record
This is the most important button on the Homepage as it allows users to overwrite data in the database. When the record button is pressed, it runs the recordEntry function to update the database. Here is the code for the record button:
```dart
ElevatedButton(
  onPressed: () async {
    recordEntry(startDateOfCycle, _today);
  },
  style: ButtonStyle(
    foregroundColor: WidgetStateProperty.all<Color>(textColor)
  ),
  child: const Text('Record'),
),
```

Here is the code for the recordEntry function:
```dart
void recordEntry(DateTime cycleStartDate, DateTime entryDate) async {
  var predictor = CyclePredictor();

  // Generate key from the entry date (using today's date)
  String entryKey = CycleDataUtils.dateToString(entryDate);

  // Load data
  CycleData cycleData = await CycleDataUtils.loadData();
  List<int> pastCycleLengths = cycleData.cycleLengths;
  List<String> pastCycleStartDates = cycleData.startDates;
  List<String> pastEntryDates = cycleData.entryDates;

  // Check for repeated or preceded entries based on loaded data
  bool repeated = pastEntryDates.contains(CycleDataUtils.dateToString(entryDate));
  if (repeated) {
    // Show a dialog to confirm the change of the start date
    final overrideStartDate = await repetitionDialog(pastCycleStartDates.last, CycleDataUtils.dateToString(cycleStartDate));
      
    if (overrideStartDate == null || overrideStartDate.isEmpty) return;

    if (overrideStartDate != pastCycleStartDates.last) {
      // If the dialog returns a new start date, remove the last entry from each list
      await CycleDataUtils.deleteLastEntry();
      pastCycleLengths.removeLast();
      pastCycleStartDates.removeLast();
      pastEntryDates.removeLast();
      // Assign override date as the new cycle start date
      cycleStartDate = CycleDataUtils.stringToDate(overrideStartDate);
    } else {
      // If no new date is chosen or it's the same, just return and do nothing
      return;
    }
  }
    
  if(pastCycleStartDates.isNotEmpty) {
    int precedingCounter = 0;
    bool invalidDate = false;
    while(cycleStartDate.difference(CycleDataUtils.stringToDate(pastCycleStartDates.last)).inDays <= 0 || invalidDate == true) {
      if (precedingCounter >= 3) {
        return;
      }
      final correctedStartDate = await precedingDialog(pastCycleStartDates.last, CycleDataUtils.dateToString(cycleStartDate));
      if (correctedStartDate == null || correctedStartDate.isEmpty) return;

      invalidDate = DateTime.tryParse(correctedStartDate) == null;
      if(invalidDate == true){
        precedingCounter ++;
        continue;
      }
      cycleStartDate = CycleDataUtils.stringToDate(correctedStartDate);
      precedingCounter ++;
    }
  }

  // Update data 
  CycleDataUtils.updateCycleData(cycleStartDate, pastCycleStartDates, pastEntryDates);

  cycleData = await CycleDataUtils.loadData();
  pastCycleLengths = cycleData.cycleLengths;

  //predict new cycle length based on past cycle lengths
  int predLength = predictor.predictLength(pastCycleLengths);

  // Create new entry string
  String newEntry = '$predLength ${CycleDataUtils.dateToString(cycleStartDate)}';

  // Save the new data to Hive
  await CycleDataUtils.writeCycleData(entryKey, newEntry);
  ScaffoldMessenger.of(context).showSnackBar(
    SnackBar(content: Text('Date recorded successfully!'))
  );
}
```

The logic behind this function is straightforward and involves the following steps:

1. Load the data.
2. Check for a repeating error (explained by Zi Cai zc348).
3. Check for a preceding error (explained by Zi Cai zc348).
4. Update the database.
5. Load the data again.
6. Write new data into the database. The data format will be explained in later sections.

Details on Steps 2 and 4:

Step 2: If there is a repeating error, the last repeated entry will be removed from the database.

Step 4: Updating the previous cycle length based on the current entry is necessary as the initial predictions may be inaccurate. The updated last cycle length is the difference between the new cycle start date and the previous cycle start date. Here is the code for the updateCycleData function in utils.dart:
```dart
// Update cycle data with new entry calculations.
static Future<void> updateCycleData(DateTime cycleStartDate, List<String> pastCycleStartDates, List<String> pastEntryDates) async {
  if (pastCycleStartDates.isNotEmpty && pastEntryDates.isNotEmpty) {
    try {
      DateTime lastStartDate = stringToDate(pastCycleStartDates.last);
      int daysDifference = cycleStartDate.difference(lastStartDate).inDays;
      String lastEntry = '$daysDifference ${pastCycleStartDates.last}';
      String lastKey = pastEntryDates.last;

      deleteLastEntry();  // Await deletion of the last entry.
      writeCycleData(lastKey, lastEntry);
    } catch (e) {
      print('Error updating cycle data: $e');
      throw Exception('Failed to update cycle data: $e');
    }
  } else {
    print("No data to update");
  }
}
```

##### Refresh
This button is used to fetch changes in the database by simply reloading the data:
```dart
void refreshData() {
  setState(() {
    _cycleDataFuture = CycleDataUtils.loadData();
  });
}
```

### Dark Mode

A Dark mode toggle is added to the SettingPage. 

<img width="194" alt="Figure_3" src="https://github.com/Technology-for-the-Poorest-Billion/2024-IMMI/assets/133856676/889d45ae-de29-47e3-ad5d-a9f6a4edf6b2">

To enable dark mode for the entire application, we have a separate `theme_provider.dart` and initialize it in `main.dart`:

```dart
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  runApp(
    ChangeNotifierProvider(
      create: (_) => ThemeProvider(ThemeData.light()),
      child: PeriodTrackerApp(),
    ),
  );
}
```

For example, this is how dark mode theme is implemented on the home page:
```dart
// Adjust colors dynamically based on theme
var isDarkMode = Theme.of(context).brightness == Brightness.dark;
var textColor = isDarkMode ? Colors.white : Colors.black;
```

The colours for light/dark mode can be selected by the application developer.

## Backend Development

The major part of the backend development of the project is to enable local data storage that can only be accessed within our application, ensuring data privacy.

### Local Data Storage

After conducting online research, I discovered a database format called IndexedDB, which is stored in the local web browser. IndexedDB data is stored corresponding to the URL of the web application and cannot be accessed by other applications. Additionally, the data is persistent across sessions, allowing users to access their previous data. 

With this understanding, I collaborated with GPT to build the local data storage portals using a Flutter package called Hive. For our web application, we created two database boxes to store the cycle data and diary data respectively.

To access the database, an initialization is needed in `main.dart`:
```dart
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Hive.initFlutter();
  await Hive.openBox<String>('cycleData');
  await Hive.openBox<String>('diaryBox');
  runApp(
    ChangeNotifierProvider(
      create: (_) => ThemeProvider(ThemeData.light()),
      child: PeriodTrackerApp(),
    ),
  );
}
```

#### Cycle Data Storage

The IndexedDB data is stored in a key-value format. In collaboration with Zi Cai, who developed the prediction and other relevant algorithms, the cycle data is stored in the following format: The key is the date when the data is entered, usually today. The value is in the format of 'cycle length' + 'space' + 'cycle start date'. For example, if the user inputs the current day of the cycle with 5 days on the 6th of June as the first entry, the data is stored as shown below:

<img width="1798" alt="Figure_4" src="https://github.com/Technology-for-the-Poorest-Billion/2024-IMMI/assets/133856676/1b3a60c2-e5a4-4e47-b8ea-1e09b7099cb8">

A class called `CycleData` is created to handle the data:

```dart
class CycleData {
  List<int> cycleLengths;
  List<String> startDates;
  List<String> entryDates;
  CycleData(this.cycleLengths, this.startDates, this.entryDates);
}
```

Additionally, a separate file named utils.dart is created to add a class of utilities that can be used to manipulate the database, such as reading the database, adding data, deleting entries, etc. The code is shown below with comments explaining the use of each function:
```dart
// Utility class for managing cycle data using the Hive database.
class CycleDataUtils {
  // Private getter to access the Hive box where cycle data is stored.
  static Box<String> get _box => Hive.box<String>('cycleData');

  // Save cycle data to the Hive database.
  static Future<void> writeCycleData(String key, String value) async {
    await _box.put(key, value);
  }

  // Retrieve cycle data from the Hive database.
  static String? readCycleData(String key) {
    return _box.get(key);
  }

  // Convert a DateTime to a formatted string (YYYY-MM-DD).
  static String dateToString(DateTime date) {
    String year = date.year.toString().padLeft(2, '0');
    String month = date.month.toString().padLeft(2, '0');
    String day = date.day.toString().padLeft(2, '0');
    return '$year-$month-$day';
  }

  // Convert a formatted string back to a DateTime object.
  static DateTime stringToDate(String date) {
    return DateTime.parse(date);
  }

  // Generate a string entry for a cycle record.
  static String generateEntry(int cycleLength, DateTime cycleStartDate, DateTime entryDate) {
    return '${cycleLength.toString()} ${dateToString(cycleStartDate)} ${dateToString(entryDate)}';
  }

  // Split a stored entry back into its component parts.
  static List<dynamic> separateEntry(String entry) {
    List<String> separated = entry.split(' ');
    int cycleLength = int.parse(separated[0]);
    String cycleStartDate = separated[1];
    String entryDate = separated[2];
    return [cycleLength, cycleStartDate, entryDate];
  }

  // Delete the most recent entry in the database.
  static Future<void> deleteLastEntry() async {
    if (_box.isNotEmpty) {
      var lastKey = _box.keys.last;
      await _box.delete(lastKey);
    }
  }

  // Clear all entries from the database.
  static Future<void> deleteAllEntry() async {
    await _box.clear();
  }

  // Read all cycle data from the database and return it as a map.
  static Future<Map<String, String>> readAllCycleData() async {
    Map<String, String> allData = {};
    var boxMap = await _box.toMap();
    boxMap.forEach((key, value) {
      allData[key.toString()] = value.toString();
    });
    return allData;
  }

  // Retrieve all cycle data and convert it into a list of structured data.
  static Future<List<TableCycleData>> getAllCycleData() async {
    Map<String, String> allData = await readAllCycleData();
    List<TableCycleData> pastData = [];

    for(String key in allData.keys) {
      String cycleLength = allData[key]!.split(' ')[0];
      String cycleStartDate = allData[key]!.split(' ')[1];
      pastData.add(TableCycleData(
        entryDate: key,
        cycleStartDate: cycleStartDate,
        cycleLength: cycleLength
      ));
    }
    return pastData;
  }

  // Load data from the database and construct a CycleData instance.
  static Future<CycleData> loadData() async {
    Map<String, String> allData = await readAllCycleData();
    List<int> pastCycleLengths = [];
    List<String> pastCycleStartDates = [];
    List<String> pastEntryDates = [];

    for (var entry in allData.entries) {
      String entryKey = entry.key;
      String? pastDataString = entry.value;
      List<String> parts = pastDataString.split(' ');
      if (parts.length >= 2) {
        pastCycleLengths.add(int.parse(parts[0]));
        pastCycleStartDates.add(parts[1]);
        pastEntryDates.add(entryKey);
      }
    }

    return CycleData(pastCycleLengths, pastCycleStartDates, pastEntryDates);
  }

  // Update cycle data with new entry calculations.
  static Future<void> updateCycleData(DateTime cycleStartDate, List<String> pastCycleStartDates, List<String> pastEntryDates) async {
    if (pastCycleStartDates.isNotEmpty && pastEntryDates.isNotEmpty) {
      try {
        DateTime lastStartDate = stringToDate(pastCycleStartDates.last);
        int daysDifference = cycleStartDate.difference(lastStartDate).inDays;
        String lastEntry = '$daysDifference ${pastCycleStartDates.last}';
        String lastKey = pastEntryDates.last;

        deleteLastEntry();
        writeCycleData(lastKey, lastEntry);
      } catch (e) {
        print('Error updating cycle data: $e');
        throw Exception('Failed to update cycle data: $e');
      }
    } else {
      print("No data to update");
    }
  }
}
```

#### Diary Data Storage

Similarly, the diary is also stored in a key-value format. The key is the entry date and the value is in the format 'title' + '////' + 'content'. An example is shown below:

<img width="1798" alt="Figure_5" src="https://github.com/Technology-for-the-Poorest-Billion/2024-IMMI/assets/133856676/fb6cc1b8-56bc-4f71-8848-fec8ddcbe405">

A `DiaryDataUtils` class is created to handle diary data. Zi Cai and I both worked on the code for this class. Below is the code:
```dart
class DiaryDataUtils {
  // Access the diary data stored in a separate Hive box.
  static Box<String> get _box => Hive.box<String>('diaryBox');

  // Save a diary entry to the Hive database.
  static Future<void> writeData(String key, String value) async {
    try {
      await _box.put(key, value);
      print('Data saved');
    } catch (e) {
      print('Error saving data: $e');
    }
  }

  // Retrieve a diary entry from the Hive database.
  static String? readData(String key) {
    try {
      var data = _box.get(key);
      print('Read data: $data');
      return data;
    } catch (e) {
      print('Error reading data: $e');
      return null;
    }
  }

  // Get all diary entries as a map.
  static Map<String, String> getAllEntries() {
    return Map.fromEntries(
      _box.keys.cast<String>().map((key) => MapEntry(key, _box.get(key) ?? "No entry found"))
    );
  }

  // Delete a specific diary note.
  static Future<void> deleteNote(String key) async {
    if(_box.keys.contains(key)) {
      await _box.delete(key);
    }
  }

  // Retrieve all notes from the database and convert them into structured data.
  static Future<List<Note>> getAllNotes() async {
    Map<String, String> allData = {};
    List<Note> pastData = [];

    var boxMap = await _box.toMap();
    boxMap.forEach((key, value) {
      allData[key.toString()] = value.toString();
    });

    for(String key in allData.keys) {
      String title = allData[key]!.split('////')[0];
      String description = allData[key]!.split('////')[1];
      pastData.add(Note(
        title: title,
        description: description,
        notedate: CycleDataUtils.stringToDate(key)
      ));
    }
    return pastData;
  }
}
```

## Technical Tips to Note

- **Constant URL for Local Data Storage**: We encountered an issue where data storage was not persistent during debugging. We resolved this by manually locking the debugging URL. Here is an example of how to do it: run this line of code in the Flutter application folder instead of debugging using the IDE, with the URL fixed at port 64900: 

```bash
$ flutter run -d chrome --web-port=64900
```

- **Immediate Data Access**: To access the data immediately after overwriting, async and await need to be implemented. Otherwise, the change in the database cannot be fetched in time.

## GPT Prompting

GPT-4 assisted in building the framework and the local data storage. There are three interesting points to note:

1. **Chain of Thought Prompting**: Include 'think step by step' in the prompt. This approach makes it easier to understand and improve the performance.
2. **Specified Output Format**: Specifying the output format reduces the use of tokens and ensures the code generated is within the limit.
3. **Developer Knowledge**: The developer needs to have knowledge of the coding language, as some errors need to be identified and corrected by the developer. The GPT might not see the mistake it made even after several trials.

An example of the prompt and output is as below:

<img width="931" alt="Figure_6" src="https://github.com/Technology-for-the-Poorest-Billion/2024-IMMI/assets/133856676/0fb1af6a-a502-47ff-9f5b-3ac35df2cc18">
