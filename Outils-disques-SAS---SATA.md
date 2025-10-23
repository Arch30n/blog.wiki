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

# Format 512 or 4K :

`sudo sg_format -e -v -F -t=1 --size=512 ou 4096 /dev/sdX`

Exemple : 

`for i in {a..m} ; do echo "__ Disk : sdb$i __"; sudo sg_format -e -v --format --ffmt=1 --size=512 /dev/sdb$i; done`

Link : https://www.truenas.com/community/threads/troubleshooting-disk-format-warnings-in-truenas-scale.106051/page-9

Hugo Utiliy for HGST drives
`https://www.truenas.com/community/resources/hugo.203/`

