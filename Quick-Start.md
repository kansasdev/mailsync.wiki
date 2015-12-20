# Quick Start and known issues
Let's assume you have mail server which uses Exchange Active Sync Protocol and you can sync using mobile client on Windows Phone, Windows Mail, Android, IoS but unfortunately, by design, you can't with Outlook..
After installing my AddIn you have to press:
* _Sync Online_ buton entering neccessary informations
* _Pick Windows Mail Directory Up_ buton and choosing right directory (inbox or sent items) to convert mail to msg format of Outlook program
*  _Import to Outlook_ button to import emails to choosen directory of Outlook folder structure

## Known issues
* I haven't discovered yet how properly set sync period time in Exchange Active Sync protocol, so sometimes my program is syncing mails not as you may expect - program is choosing shorter or longer period of time, especially when you are syncing Sent Items folder, don't have idea how to fix it at the moment
* If your language has special national characters, encoded emails might be decoded not properly - let me know if you have problems because it is needed to fill table inside code then.
* When converting emails sharing violation sometimes is appearing, working now to fix it