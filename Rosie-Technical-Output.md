# Introduction
Menstrual cycle health education is not an accessible resource for all women around the globe. The issue of low awareness and accessibility to menstrual health education means there is urgent need to develop a tool to educate and provide assistance with menstrual cycle health. We proposed to develop an informative period tracker website which is accessible to all and reliable with cycle predictions. The app also aims to achieve the goal of prioritising data security and privacy unlike certain other period tracker apps. Barry and Charles took lead on that side of the app, along with prediction algorithm and main framework. I mainly focussed on working on the educational aspect of the website as well as the accessibility and user customisation side of the website. This addresses the sustainable goal of Good Health and Well-Being and Gender Equality. 

# Educational Output
The Educational Output is displayed on the Information Page on the IMMI Period Tracker Website. This is split into 4 sections; the 4 Stages of the Menstrual Cycle section, the Common Symptoms and Tips section, the About IMMI section and the Frequently Asked Questions section. These sections are used as a teaching tool for young women who maybe don't have access to educational resources. This can help provide a sense of community which reduces feelings of isolation related to menstrual health. It can help the user find a sense of empowerment by demystifying the menstrual cycle and promoting open discussions about your period. It also helps the user gain a better understanding of their menstrual cycle, helping them recognise symptoms throughout the different phases and reducing anxiety related to unexpected periods.

## Description of Code
The code for the educational section is split over three files:
1. https://github.com/Technology-for-the-Poorest-Billion/2024-IMMI/web_app/lib/info_page.dart.
2. https://github.com/Technology-for-the-Poorest-Billion/2024-IMMI/web_app/assets/translations/en.json.
3. https://github.com/Technology-for-the-Poorest-Billion/2024-IMMI/web_app/assets/translations/es.json.

All the English text that is displayed on the information page is stored under en.json. All the Spanish text that is displayed on the information page is stored under es.json. All boxes of text is stored in both these files. For the information Page, the file info_page.dart has all information needed to display the educational output. The sections can be split up into 5 classes: 
- TitleSection() class is used to introduce the information page and describe briefly the menstrual cycle,
- StageCard() presenting the 4 stages of the menstrual cycle,
- AdditionalSection() displaying the Common Symptoms section,
- AddittonalSectionAbout() displaying the About IMMI section,
- FaqTitle() and Faqsection() displaying the FAQ section.

As you can see below, the InfoPage() class builds the scaffold for the page, adds an appbar feature with the title of the page, adds a scrollview function to make the screen scrollable. Then, the rest of the classes are defined with all the required text from the language files.

```Dart
class InfoPage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    // Determine text color based on theme
    Color textColor = Theme.of(context).brightness == Brightness.dark ? Colors.red: Colors.black;

    return Scaffold(
      appBar: AppBar(
        title: Text(AppLocalizations.of(context)!.translate('info_title') ?? 'Information', style: TextStyle(color: Colors.black)),
        backgroundColor: Color.fromARGB(255, 255, 217, 187),
        centerTitle: true,
      ),
      body: SingleChildScrollView(
        child: Column(
          children: [
            TitleSection(
              infotitle: 'infotitle',
              infoDescription: 'infoDescription',
              textColor: textColor,
            ),
            Container(
            child: GridView.count(
              shrinkWrap: true,
                crossAxisCount: 2,
                childAspectRatio: 0.9,
                padding: const EdgeInsets.all(4.0),
                mainAxisSpacing: 8.0,
                crossAxisSpacing: 8.0,
                children: [
                  StageCard(
                    title: 'stage1',
                    subtitle: 'stage1Description',
                    bio: 'bio1',
                    emo: 'emo1',
                    phys: 'phys1',
                    ex: 'ex1',
                    diet: 'diet1',
                    backgroundColor:  Color(0xFFFFCDD2),
                    textColor: textColor,
                  ),
              StageCard(
                    title: 'stage2',
                    subtitle: 'stage2Description',
                    bio: 'bio2',
                    emo: 'emo2',
                    phys: 'phys2',
                    ex: 'ex2',
                    diet: 'diet2',
                    backgroundColor: Color(0xFFC8E6C9),
                    textColor: textColor,
                  ),  
              StageCard(
                    title: 'stage3',
                    subtitle: 'stage3Description',
                    bio: 'bio3',
                    emo: 'emo3',
                    phys: 'phys3',
                    ex: 'ex3',
                    diet: 'diet3',
                    backgroundColor: Color(0xFFBBDEFB),
                    textColor: textColor,
                  ),  
              StageCard(
                    title: 'stage4',
                    subtitle: 'stage4Description',
                    bio: 'bio4',
                    emo: 'emo4',
                    phys: 'phys4',
                    ex: 'ex4',
                    diet: 'diet4',
                    backgroundColor: Color(0xFFFFF9C4),
                    textColor: textColor,
                  ), 
                ],
            ),
            ), 
 
            AdditionalSection(
                      adTitle: 'AdditionTitle',
                      adDescription: 'AdditionDescription',
                      Cramps: 'Cramps',
                      Breakouts: 'Breakouts',
                      TB: 'TB',
                      Fatigue: 'Fatigue',
                      Bloating: 'Bloating',
                      backgroundColor: Color(0xFFE1BEE7),
                      textColor: textColor,
                  ),
            AdditionalSectionAbout(
                  Abouttitle: 'AboutTitle',
                  Aboutdescription: 'AboutDescription',
                  backgroundColor: Color(0xFFE0F7FA),
                  textColor: textColor,
              ),
            
            FaqTitleSection(FAQTitle: 'FAQTitle', textColor: textColor),
            FaqSection(question: 'q1', answer: 'a1', textColor: textColor), 
            FaqSection(question: 'q2', answer: 'a2', textColor: textColor),
            FaqSection(question: 'q3', answer: 'a3', textColor: textColor),
            FaqSection(question: 'q4', answer: 'a4', textColor: textColor),
            FaqSection(question: 'q5', answer: 'a5', textColor: textColor),
            FaqSection(question: 'q6', answer: 'a6', textColor: textColor),
            FaqSection(question: 'q7', answer: 'a7', textColor: textColor),
            FaqSection(question: 'q8', answer: 'a8', textColor: textColor),
            FaqSection(question: 'q9', answer: 'a9', textColor: textColor),
          ]
                    ),
              ),
            );
  }
}
```
The InfoPage() stateless widget defines each line of text, which is taken from the en.json file, in each section and each of the classes mentioned earlier uses this defined text in a text box with the AppLocalizations function. This function will be discussed later as it's part of the language setting. The text box can then be styled with the font size and whether the text should be bold or not. This is quite simple to edit. If you want to edit the text, change the words in the en.json file (Make sure you translate this to Spanish in the es.json file). If you want to edit the design, you can change the font size and style in each text() location and you can change the colour of the widget in each colour definition in the InfoPage() class.
The widgets are fun pastel colours to go with the IMMI colour theme and for the FAQ section, an expanded function is used for each of the questions so you can click on the questions to see the answers.

## Resources
- Most of the information about the 4 Stages of the Menstrual Cycle, the Frequently Asked Questions and the About IMMI Section was found here: https://docs.google.com/document/d/1amqTM0QuJ3CSGO3svtoG-K0Dc8xqNDrBFRcqgRiGOFo/edit
- Information found for the Common Symptoms and Tips section was found here:
https://www.healthline.com/health/womens-health/period-signs#typical-menstrual-symptoms
- Information about expanded widgets was found here:
https://medium.com/@naveenjose24/flutters-expanded-vs-flexible-widgets-demystifying-their-usage-c1ff0712c725#:~:text=%2D%20The%20Expanded%20widget%20evenly%20distributes,flex%20factors%20of%20the%20children.
- Information about GridView and ListView in Flutter:
https://medium.com/flutterfly-tech/flutter-listview-gridview-ce7177812b1d


# Accessibility Output
The accessibility output is seen in the settings page where you are able to change the language of the website. For now, there's only English and Spanish available in settings, but it would be very easy to add other languages to the website. This is useful because it means that this website can be used anywhere and will be accessible to all.

## Description of Code
The language setting is split over 4 files:
1. https://github.com/Technology-for-the-Poorest-Billion/2024-IMMI/web_app/lib/app_localizations.dart.
2. https://github.com/Technology-for-the-Poorest-Billion/2024-IMMI/web_app/assets/translations/en.json.
3. https://github.com/Technology-for-the-Poorest-Billion/2024-IMMI/web_app/assets/translations/es.json.
4. https://github.com/Technology-for-the-Poorest-Billion/2024-IMMI/web_app/lib/setting_page.dart.

As mentioned earlier, there are two pages for all the text files, en.json and es.json. The en.json file has all the english translations, and the es.json file has all the Spanish translations. Both have the exact same text information defined under the same definition name but are in two different languages. To add another language, you would have to add another json file, name it after the language and translate all of the text into that language. You would then have to add the file as one of the options in the setting_page.dart by adding it to the SettingsPageState() class as a drop down menu choice, like the other two. You would also have to add it to the AppLocalizationsDelegate() class, like the other two in app_localizations.dart file. The app_localizations.dart file basically picks which json file to use by linking it to the language selected in settings. This is why all the text() sections throughout every file has an AppLocalizations function where the text file will run through the app_localizations.dart file and will output the language selected, as shown in an example below.
```Dart
Text(
            AppLocalizations.of(context)!.translate(infotitle) ?? infotitle,
            style: TextStyle(fontSize: 24.0, fontWeight: FontWeight.bold, color: textColor),
          ),
```
This bit of code can be found to translate the defined bit of text infotitle which was defined in the InfoPage() class. This definition can be seen below from the InfoPage() class.
```Dart
TitleSection(
              infotitle: 'infotitle',
              infoDescription: 'infoDescription',
              textColor: textColor,
            ),
```
This code takes then looks into either the en.json or es.json file, depending on the language selected. It will then display the text that's the value of  infotitle. We can see in the en.json file:
```Dart
  "infotitle": "Understanding Stages of the Menstrual Cycle",
```
And in the es.json file:
```Dart
 "infotitle": "Comprender las Etapas del Ciclo Menstrual",
```
This changes the language of each of the texts listed making the website accessible to all. In the future, hopefully all languages will be implemented.

## Resources
- Step-by-step of how to implement flutter internationalization using json files: https://medium.com/@anilcan/flutter-internationalization-by-using-json-files-f91468d86df0
- How to add a drop down menu: https://www.dhiwise.com/post/best-practices-for-using-flutter-dropdown-men

# Conclusion
As a group, we managed to create an educational website that is able to track your menstrual cycle while storing the data privately. To find out more about the website, go to https://technology-for-the-poorest-billion.github.io/2024-IMMI/.