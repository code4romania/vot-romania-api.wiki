There are two main data sets that drive vot-romania: the **decision tree** of questions used to for the question flow on the client app and the **polling stations** so that the user can find the polling station nearest to them. 

The decision tree is currently [hardcoded in the client application](https://github.com/code4romania/vot-romania-client/blob/6e107b3ea0177ba48935fad6d83c21f87bd638e7/components/VotersGuide.vue#L43).

The polling stations are stored in the DB and there is a mechanism in place to import this data.

### Importing Polling Stations
In order to import polling stations you will need access to the /admin area and a user login with _polling-stations_ scope. 
Make sure to populate the following env settings during deploy in order to have this user set up:
* UserSettings__Users__0__UserName
* UserSettings__Users__0__Name
* UserSettings__Users__0__Password
* UserSettings__Users__0__Scopes__0

It also helps if you have an existing sql script to have already resolved some of the polling station addresses (this will minimize import time). One such script can now be found in [/sql/ResolvedAddressesData.sql](https://github.com/code4romania/vot-romania-api/tree/develop/sql) 
Run this import script and you should have data in the *ResolvedAddresses* table.

Next, we will import the Excel polling station data.
Log into the /admin area using your admin user and go to *Import polling stations*, upload your Excel file. After it is uploaded you should see the import start to process batches of polling stations (filter by status Not processed to see how many are left to process). 
After all the records have *Success* status click on *Finish import* so the data will be swapped to the correct tables. 

If the import is successful you will see data has been populated to the *PollingStations* and *PollingStationAddresses* tables. 

