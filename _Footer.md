
# STEP 1
# Go to the lang folder
This folder will hold all of the language files.


![](<img width="117" alt="Screenshot 2020-09-18 222755" src="https://user-images.githubusercontent.com/59314201/93628785-94b42780-fa00-11ea-96da-d0f9971098d1.png">)


These files will contain only simple key-value pairs of strings. Using JSON!

# STEP 2

After adding language file go to the main.dart and

Creates a new Locale object. The first argument is the primary language subtag, the second is the region (also referred to as 'country') subtag.

For example:

 
 
`Locale swissFrench = Locale('fr', 'CH');`

`Locale canadianFrench = Locale('fr', 'CA');`

The primary language subtag must not be null. The region subtag is optional. When there is no region/country subtag, the parameter should be omitted or passed null instead of an empty-string.

The subtag values are case sensitive and must be one of the valid subtags.
And add the object in supportedLocales list


# STEP 3
go to the config folder and open the App_localizations.dart file
in the isSupported method add the language code in the list.



