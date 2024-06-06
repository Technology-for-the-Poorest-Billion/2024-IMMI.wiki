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
