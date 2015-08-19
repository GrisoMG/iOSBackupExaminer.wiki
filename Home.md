Welcome to the iOSBackupExaminer wiki!

# Requirements

iOSBackupExaminer needs Python version 2.7 and the following packages  
  PySide  
  Phonenumbers  

# How to use  
  
python2.7 main.py  

Will start the main window.  
Here you can open an (password protected) iOS backup.  

You can also run a single report with the following commands

## SMS Extract:

usage: sms_xtract.py [-h] [-s SMSFILE] [-a ABFILE] [-o OUTFILE]  

Converts an iOS SMS database to HTML.

optional arguments:  
  -h, --help            show this help message and exit  
  -s SMSFILE, --smsdb SMSFILE  
                        input 'SMS Database' (iPhone) file to scan  
  -a ABFILE, --abdb ABFILE  
                        input 'Addressbook Database' (iPhone) file to scan  
  -o OUTFILE, --outfile OUTFILE  
                        optionally choose name of output file  

## Threema Extract:

usage: threema_xtract.py [-h] [-o OUTFILE] infile

Converts a Threema database to HTML.

positional arguments:
  infile                input 'ThreemaData.sqlite' (iPhone) file to scan

optional arguments:
  -h, --help            show this help message and exit
  -o OUTFILE, --outfile OUTFILE
                        optionally choose name of output file

## Call History

usage: callhistory_xtract.py [-h] [-i CALLFILE] [-a ABFILE] [-o OUTFILE]

Converts an iOS call history database to HTML.

optional arguments:
  -h, --help            show this help message and exit
  -i CALLFILE, --callhistorydb CALLFILE
                        input 'SMS Database' (iPhone) file to scan
  -a ABFILE, --abdb ABFILE
                        input 'Addressbook Database' (iPhone) file to scan
  -o OUTFILE, --outfile OUTFILE
                        optionally choose name of output file

## AddressBook Extract

usage: addressbook_xtract.py [-h] [-a ABFILE] [-p PICFILE] [-o OUTFILE]

Converts an Addressbook database to HTML.

optional arguments:
  -h, --help            show this help message and exit
  -a ABFILE, --abdb ABFILE
                        input 'Addressbook Database' (iPhone) file to scan
  -p PICFILE, --picdb PICFILE
                        input 'AddressbookImages Database' (iPhone) file to
                        scan
  -o OUTFILE, --outfile OUTFILE
                        optionally choose name of output file

## Whatsapp Extract

usage: whatsapp_xtract.py [-h] [-c CONTACTS] [-o OUTFILE] infile

Converts a Whatsapp database to HTML.

positional arguments:
  infile                'ChatStorage.sqlite' (iPhone) file to scan

optional arguments:
  -h, --help            show this help message and exit
  -c CONTACTS, --contacts CONTACTS
                        'Contacts.sqlite' (iPhone) contacts database
  -o OUTFILE, --outfile OUTFILE
                        optionally choose name of output file
