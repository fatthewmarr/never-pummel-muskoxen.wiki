## Data Model

![Physical Model of the database used in the GetIt app](https://i.imgur.com/YOoKSbL.jpg)

### Dictionary of Database Terms

* **Studysets** : A _Studyset_ is  a collection of question and answer formatted flashcards related to a specific topic. The topic is indicated in the title of the _Studyset_. _Studysets_ are created by users.
* **Question Answers** : A _Question Answers_ object holds a question and an answer. Each _Question Answers_ object belongs  to a specific _Studyset_. _Question Answers_ objects are created by the creator of a _Studyset_ and can be edited by that user.
* **Study Sessions** : A _Study Session_ is a meetup to study a specific topic. A _Study Session_ consists of a name indicating the topic to study, a location indicating the location to study at, and a date and time indicating the time of the session. _Study Sessions_ are created by users.