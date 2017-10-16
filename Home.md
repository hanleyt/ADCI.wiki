# Welcome to the ADCI wiki!

Here are instructions on how to maintain the ADCI website, including:
1. The database tables
2. How to update the data in the database tables  
   2.1 Updating Festivals  
   2.2 Updating Groups  
   2.3 Updating Nights (i.e. Festival Lineups)  
   2.4 Updating Results  
3. How to update what is displayed on the website

## 1. The database tables

Shown below is a diagram of the data model for 2016:
![2016 Data Model](https://github.com/hanleyt/ADCI/blob/master/wiki/2016DataModel.png)

* Each table ending in 2016 is recreated each year
  * A CPanel CRON Job will automatically create all of the necessary database tables needed for each year on the 1st of January each year.
* The Adjudicators table and the two Plays tables are not recreated each year, as the same data is used every year. 
  * You will need to add a new play or adjudicator to these tables when necessary
* After the Festivals table and the Groups table are created, the data from the previous year is copied into them.
  * As this data doesnt change a lot you just need to modify the data in these tables where necessary
* The Nights table and the Results table are created empty every year.
  * You need to fill in the Nights tables as you receive festival lineups
  * You need to fill in the Results table as you receive the festival results

## 2. How to update the data in the database tables

Firstly, to access the ADCI database:
* Log in to https://cpanel.adci.ie
* Open phpMyAdmin
* Select the adciie_database
![](https://github.com/hanleyt/ADCI/blob/master/wiki/AccessDatabase.gif)

### 2.1 Updating Festivals
* Select the Fesitval table
  * e.g. `ONE_ACT_FESTIVALS_2017` or for three act festivals `FESTIVALS_2017`

* Edit/Delete festivals:
![](https://github.com/hanleyt/ADCI/blob/master/wiki/EditFestival.gif)

* Create a new festival:
![](https://github.com/hanleyt/ADCI/blob/master/wiki/CreateFestival.gif)

*Note: If an Adjudicator is not available in the dropdown list you will have to add him/her to the Adjudicators table first.
* TODO -  description of festival table fields and what they correspond to

### 2.2 Updating Groups
* Select the Group table
  * e.g. `ONE_ACT_DRAMA_GROUP_2017` or for three act festivals `DRAMA_GROUP_2017`

* Create/Edit/Delete groups in the same manner as the Festival table
  * Note: If a Play is not available in the dropdown list you will have to add it to the plays table first. The two play tables are `ONE_ACT_PLAY` and `PLAY`

### 2.3 Updating Nights (i.e. Festival Lineups)
* Select the Nights table
  * e.g. `ONE_ACT_NIGHTS_2017` or for three act festivals `NIGHTS_2017`

* Create/Edit/Delete nights in the same manner as the Festival table
  * Note: Nights are displayed in chronological order. If multiple plays are on the same day, the times must be specified so that they display in correct order.

### 2.4 Updating Results
* Select the Results table
  * e.g. `ONE_ACT_FESTIVAL_RESULTS_2017` or for three act festivals `FESTIVAL_RESULTS_2017`

* Create/Edit/Delete Results in the same manner as the Festival table

## 3. How to update what is displayed on the website
TODO
