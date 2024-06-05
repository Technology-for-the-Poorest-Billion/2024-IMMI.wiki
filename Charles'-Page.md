<h1 align="center">
  Technical Output
</h1>

Throughout the project, I mainly focused on implementing the **cycle prediction algorithm**, **creating a diary page** for users to record their states, and **producing a simple data page** for user input visualization. All of these required collaborations with Barry (bg432) on data access and storage, as well as the parent company to acquire the preliminary version of the code. After completion of the backend tasks, I was also involved in user interface design to perfect our deliverables. <br />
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
As explained above, predictions are only made when the user entry is valid, this requires checking using the code below. This is why it is important to think from the user's perspective, and I have managed to develop this skill through this process. We observed that there are 2 main types of logic errors: repetition and preceding error.

1. Repetition error: more than 1 records are made on the same day, this could be the result of an accident or an attempt to replace the last erroneous input.
2. Preceding error: the recorded cycle_start_date precedes the previous cycle_start_date, this could be caused by negligence during input.

To rectify these logic errors, I decided to use pop-up dialog boxes to provide users with options: selection/cancel/persist. The boxes are shown in the images below:

<p align="center">
  <img width="350" alt="repbox" src="https://github.com/Technology-for-the-Poorest-Billion/2024-IMMI/assets/98086762/49c455dc-1aa1-41c9-b11e-885f0c5ab22c">
  <img width="340" alt="prebox" src="https://github.com/Technology-for-the-Poorest-Billion/2024-IMMI/assets/98086762/be4c24a5-2dab-4f32-a582-efeeeff7d8e1" hspace=30>
</p>

I created a checkEntry method within the class that sets the state for the home page, where the "record" button is located. This method is called whenever the button is pressed. Note that this method is a collaborative effort between me and Barry (bg432), he helped immensely in figuring out the logic and provided me with functions that read, save, and update data.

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
<br />

<h3 align="center">
  Personal Diary
</h3>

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

<br />

<h2 align="center">
  Data Storage
</h2>

```dart

```