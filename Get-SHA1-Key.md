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
![Gradle Setting Option ](https://photos.google.com/share/AF1QipN1DLo-qVFEVcLXNg3fRjGAXvtC_kImuf8BImTLRmMAp6IuQ1oP-OShH3qPR4zXSg/photo/AF1QipOf2usetA6KJPjO1B2-4TJB5Z6Xs93TwG3Z67a5?key=T01FOHBHbkxQOHgzckNZTlBPLWV0dWJHbVVDQ093)

Just go to setting and Click on Experimental option and **Do un-Check 'Do Not Build Gradle List during Gradle Sync'**
and Restart your android Studio.

After restart you'll find Task option as we saw previous version.

![Find SHA1 Key ](https://photos.google.com/share/AF1QipMT88SGOYQwAopzrbfY9yTOjbtrPmo8YnlvAuzo8hyc7KHSvq52PoRETQRtmLZ2pA/photo/AF1QipPyQ_WVfmT5FrSONKTY_rRVklcEdlldrFDGjU9e?key=UUR5TDBueHZTSThGY2UwNjdNU042QjVqT25tZUl3)


 