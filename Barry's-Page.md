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

The Home Page is the main user interface of our web-based application. On the homepage, a three-month calendar is shown in the middle that can visualize the previous cycle data and future predictions. An example is shown in the figure below. [insert the figure]

#### Guide for Use

Above the calendar, there is an input block where the user can enter the current day of the cycle, with the corresponding cycle start date shown at the top. A reset button on the left allows the user to reset the current day of the cycle back to today. The record button on the right is for recording the data.

At the top bar, there are two icons representing refresh and jump to today. Once the data has been changed by either input or removal, the user must click the refresh button to visualize the changes on the calendar. This functionality could be automated in future updates.

#### Calendar

As mentioned above, the calendar spans three months. Here is an example of how it looks with previous cycle data and predictions. [Insert a figure]

The green dots represent previous cycle start dates, with days 8 to 18 as the fertile window shaded in yellow. The blue dot indicates today. The purple dot marks the next predicted cycle start date, and the red dots denote the predicted fertile window.

Here are the codes to achieve some key functions.

Three calendar view:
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
markerBuilder: (context, day, events) {
                      List<Widget> markers = [];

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

                      // Mark previous cycles' fertile windows
                      for (int i = 0; i < fertileStarts.length; i++) {
                        if (day.isAfter(fertileStarts[i]) && day.isBefore(fertileEnds[i])) {
                            return Container(
                            decoration: BoxDecoration(
                              color: previousFertileColor,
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
                      }

                      // Mark predicted fertile period for the last cycle
                      if (predictedFertileStart != null && predictedFertileEnd != null &&
                        day.isAfter(predictedFertileStart) && day.isBefore(predictedFertileEnd)) {
                        return Container(
                          decoration: BoxDecoration(
                            color: fertileColor,
                            shape: BoxShape.circle,
                          ),
                          alignment: Alignment.center,
                          padding: EdgeInsets.all(3),
                          child: Text(
                          day.day.toString(),
                          style: TextStyle(color: Colors.white),
                          ),
                        );
                      }

                      return markers.isEmpty ? null : Stack(children: markers);
                    },
```
