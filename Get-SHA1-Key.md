Hello Guys!
I've check many time to get SHA1 key after update the Android studio into 4.3.1 and new version : 2020.3.1
But I was not satisfied even after do lot of R&D on the internet.

Generally Old Method we have used so many time to get SHA1 and SHA256 key, which is

click on gradle ( Show in the menu option ) 
-> project name
-> Tasks 
-> android
-> signingReport

But when I update android studio it's doesn't show Task option in the gradle menu.

So now I do apply many test case and find the right way to solve the problem.

Check the below snipped.
![Gradle Setting Option ](https://photos.app.goo.gl/rLzcXCnqNhBvHHF6A)

Just go to setting and Click on Experimental option and **Do un-Check 'Do Not Build Gradle List during Gradle Sync'**
and Restart your android Studio.

After restart you'll find Task option as we saw previous version.

![Find SHA1 Key ](https://photos.app.goo.gl/TcSvgUGj9k73HWVS9)


 