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
![Gradle Setting](https://lh3.googleusercontent.com/pw/AM-JKLV9pWjMDYyRItUOMkTniqAzcnQr8QKXAT_oSXS0w2_yGPAtj04FJkd3bHEf6CXKpZAYgI8PhyOv0cyqs9dOuLiLV3WzJfOmNCRZr320SUwQFY8iNxnkh--AOeOv-rm3nusSi7iXwLSx0iUD5a9_pngj=w1217-h655-no?authuser=0)

Just go to setting and Click on Experimental option and **Do un-Check _'Do Not Build Gradle List during Gradle Sync'_**
and Restart your android Studio.

After restart you'll find Task option as we saw previous version.

![Find SHA1 Key ](https://lh3.googleusercontent.com/pw/AM-JKLXWKQxaWc7-clGNAP5xy9DJ8M8nbQCUD1_wbyIDOkEUAyL8zxYv10Dyy2pMtagOvUervOilH0YZODOn9b_TmZvwa_n28_nO-Yd9A5Bh_HFQBZKEm3PtTpXn109-iGSdENbEHnLbo4FWeYHIzlSA0ib6=w786-h651-no?authuser=0)


 