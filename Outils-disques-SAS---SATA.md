# RLM = Ready Light Meaning.

Use the below command for temporarily Flip the activity LED of the SAS drive.

`sdparm --set=RLM /dev/sdX`


Use the below command for permenently Flip the activity LED of the SAS drive.

`sdparm --set=RLM --save /dev/sdX`


Use the below command for clear the RLM.

`sdparm --clear=RLM /dev/sdX`

Locate disk by LED
sas2ircu list
identify hba number (probably 0)
sas2ircu 0 display
find drive in list note enclosure and slot number. if its enclosure 2 slot 21
sas2ircu 0 locate 2:21 ON
and that should flash the "issue light"

sas2ircu 0 locate 2:21 OFF
to turn it back off


Hugo Utiliy for HGST drives
`https://www.truenas.com/community/resources/hugo.203/`

# Format 512e to 4Kn :

`sudo sg_format -e -v -F -t=1 --size=512 ou 4096 /dev/sdX`
https://www.truenas.com/community/threads/troubleshooting-disk-format-warnings-in-truenas-scale.106051/page-9

