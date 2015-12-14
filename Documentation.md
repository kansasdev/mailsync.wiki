Thank you for using this program - I hope you find it useful.
For those of you which like to take a look some infos about this addin I have created this simple documentation.
First of all you have to get some infos from your email administrator like:
address of your server and **protocol** your exchange active sync server is using

Mail Sync requires following requirements:

Outlook x86 or x64 

Microsoft .NET 4.6

Visual Studio Tools for Office Runtime


Everything above is trying to be downloaded during setup if not avaliable on user machine. At first stage you have to accept my self signed certificate (Mail Sync is running with ClickOnce mechanism which requires trusted certificate - I don't have trusted one so you have to trust my self signed one - it is going to be installed in Current User/Trusted Root Certification Authority).

![add certificate](https://github.com/kansasdev/mailsync/blob/master/wiki_images/add_certificate.PNG)

Then, after downloading of neccessary components, Mail Sync is ready for use
After starting Outlook you have additional tab in your favorite mail program. Before you start to use it it is a good practise to create four directories: one for current inbox emails and second for archive inbox
Your Outlook directory tree may look like this (_arch_ and _current_ directories are added)

![add Outlook folders](https://github.com/kansasdev/mailsync/blob/master/wiki_images/outlook_cfg1.PNG)
You should repeat above step for sent items (two directories inside Outlook tree)

Then it is really helpful to create Search Folder on Folder tab for current directory (_current_) which shows any emails older than time of syncing emails of Windows Mail client - for example one month (default value in Windows Mail). You may move mails from _current_ to _arch_ - it speeds up whole process of syncing when numer of emails increase.

![create Search Folder](https://github.com/kansasdev/mailsync/blob/master/wiki_images/outlook_cfg2.PNG)

If you take a look on menu of Mail Sync you will see following tab

![Mail Sync menu](https://github.com/kansasdev/mailsync/blob/master/wiki_images/menu.PNG)

Then you may select _Sync Online_ - application is going to try sync with your remote server. First time, you will be asked for choosing server and protocol:
![Sync options](https://github.com/kansasdev/mailsync/blob/master/wiki_images/setup.png)
after that (don't try set other options unless problems with syncing) you will be asked for password and username
![Mail Sync menu](https://github.com/kansasdev/mailsync/blob/master/wiki_images/pass.png)
Third step would be choosing remote folder:
![Mail Sync menu](https://github.com/kansasdev/mailsync/blob/master/wiki_images/syncopt.png)
After remote synchronization you should press _Pick up Windows Mail Email Directory_ and choose inbox or sent local folder.
Finally, after conversion from previous step, you should choose Import To Outlook. After that emails are copied to selected directory inside Outlook (for example _current _)
After some time of using you should clean up outlook folders (_current_ to _arch_ moving) and clean up local disk archive (_Directory Cleaning_)

If you find some bugs - feel free to share them with me.

