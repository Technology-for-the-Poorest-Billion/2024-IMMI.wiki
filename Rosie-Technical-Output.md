# Introduction
Menstrual cycle health education is not an accessible resource for all women around the globe. The issue of low awareness and accessibility to menstrual health education means there is urgent need to develop a tool to educate and provide assistance with menstrual cycle health. We proposed to develop an informative period tracker website which is accessible to all and reliable with cycle predictions. The app also aimed to achieve the goal of prioritising data security and privacy unlike certain other period tracker apps. Barry and Charles took lead on that side of the app, along with prediction algorithm and main framework. I mainly focussed on working on the educational aspect of the website as well as the accessibility and user customisation side of the website. This addresses the sustainable goal of Good Health and Well-Being and Gender Equality. 

# Educational Output
The Educational Output is displayed on the Information Page on the IMMI Period Tracker Website. This is split into 4 sections; the 4 Stages of the Menstrual Cycle section, the Common Symptoms and Tips section, the About IMMI section and the Frequently Asked Questions section. These sections are used as a teaching tool for young women who maybe don't have access to educational resources. This can help provide a sense of community which reduces feelings of isolation related to menstrual health. It can help the user find a sense of empowerment by demystifying the menstrual cycle and promoting open discussions about your period. It also helps the user gain a better understanding of their menstrual cycle, helping them recognise symptoms throughout the different phases and reducing anxiety related to unexpected periods.

## Description of Code
All the text that is displayed on any of the pages is stored under repoName/web_app/assets/translations/en.json. This page is called to quite a lot on the information page. In the web_app folder, the lib folder consists of all the exported files which display the website. For the information Page, the sections can be split up into 5 classes: StageCard() presenting the 4 stages of the menstrual cycle, AdditionalSection() displaying the Common Symptoms section, AddittonalSectionAbout() displaying the About IMMI section and the FaqTitle() and Faqsection() displaying the FAQ section. The InfoPage stateless widget defines each line of text, which is taken from the en.json file, in each section and each other class uses this defined text in a text box with the AppLocalizations function. This function will be discussed later as it's part of the language setting. The text box can then be styled with the font size and whether the text should be bold or not. This is quite simple to edit. If you want to edit the text, change the word in the en.json file (Make sure you translate this to Spanish in the es.json file). If you want to edit the design, you can change the font size and style in each text() location and you can change the colour of the widget in each colour definition in the InfoPage() class.

## Resources
- Most of the information about the 4 Stages of the Menstrual Cycle, the Frequently Asked Questions and the About IMMI Section was found here: https://docs.google.com/document/d/1amqTM0QuJ3CSGO3svtoG-K0Dc8xqNDrBFRcqgRiGOFo/edit
- Information found for the Common Symptoms and Tips section was found here:
https://www.healthline.com/health/womens-health/period-signs#typical-menstrual-symptoms


# Accessibility Output

## Description of Code


## Resources

# Other Useful Information