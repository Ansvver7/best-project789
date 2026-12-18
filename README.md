# best-project789
## to be improved
Goal of the project: Analyze university students' attendance behaviour, test for hypotheses and gain valuable insights.
In this project I have collected data like student's course schedule, gate entry and attendance records from the university portal. All the participants whose records were collected were informed and agreed to share access to such with me for scientific purposes! Since such information is clearly personal, sharing it would violate their privacy rights, thus, only a small anonymized sample for demonstration is attached to the repository.
Data collection step. 
The student's university gate entry times both when entering and leaving the checkpoint are being recorded by university administration and is shared with the student through online portal, where one can query a table and see at which time he/she entried and left university territory on each given day. 
Attendance is recorded by the course instructor on each lesson to mark a student attended/absent. These marks can also be tracked by the student on the portal.
Since all the data used may only be accessed by the subjects themselves, (except for maybe uni administration/database managers) all the data has been collected through web scraping by manually accessing each participant's online portal pages.
Data cleaning step.
This step includes reformatting raw HTML markdown with the help of regular expressions into a convenient format of a pandas DataFrame for upocming manipulations. Additionally, new features like the semester number and semester's week number corresponding to the entry date have been created.