####Contacts Provider
#####Contacts Provider Organization
[![Contacts Provider table structure.](http://wear.techbrood.com/images/providers/contacts_structure.png "Contacts Provider table structure.")](http://wear.techbrood.com/guide/topics/providers/contacts-provider.html#InformationTypes "Contacts Provider table structure.")

Contacts --> people, Raw --> a summary of people, Data --> the detail of raw contacts 
other auxiliary table
#####Raw contacts
- m x raw <--> a single acount type <--> multi-sync-service

#####Notes
- Raw conteacts name in Data 

> Cauion: To use  your own account data in a raw contact row. 
 register in Account Manager
  *sample_01 maintain contacts data for your web-based servic* 
service url :`com.example.dataservice`
usr's account: `becky.sharp@dataservice.example.com`
the user must first add the account "type" (`com.example.dataservice`) and account "name" (`becky.smart@dataservice.example.com`) before your app can add raw contact rows.

#####Sources of raw contacts data
Suppose Emily Dickinson opens a browser window, logs into Gmail as emily.dickinson@gmail.com, opens Contacts, and adds "Thomas Higginson". Later on, she logs into Gmail as emilyd@gmail.com and sends an email to "Thomas Higginson", which automatically adds him as a contact. She also follows "colonel_tom" (Thomas Higginson's Twitter ID) on Twitter. ==> The Contacts Provider creates three raw contacts as a result of this work:
####Data
the data for a raw contact is stored in a ContactsContract.Data row that is linked to the raw contact's _ID value.
- Column names 
raw_contact_id 
MIMETYPE -->> define [ContactsContract.CommonDataKinds](http://wear.techbrood.com/reference/android/provider/ContactsContract.CommonDataKinds.html "ContactsContract.CommonDataKinds")
IS_PRIMARY  if the user long-presses a phone number for a contact and selects Set default --> !zero
- Generic column names 1~15
DATA1 --> index
DATE15 --> Binary Larg Object (BLOB) such as photo thumbnails

#####Type-specific column names
> Caution: add your own custom data MIMETYPE in data table must  ContactsContract.CommonDataKinds ++

####Contacts
The `CONTACT_ID` column of the` raw contacts table ContactsContract.RawContacts contains _ID ` values for the contacts row associated with each raw contacts row.
- The column LOOKUP_KEY that is a "permanent" link to the contact row
- _ID column may change 

####Data From Sync Adapters

