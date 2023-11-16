# GdriveBackup wiki!

### Actions & open issues
Here I maintain a prioritized list of things I want/need to do or are issues that must be addressed.

* Cancelation token voor de walker en de download in general

* DownloaderFacade | Download all | DownloadChanges ( since ) - de facade exposed

*  De downloads per folder in een thread runnen (zijn we sneller klaar).

* Maintain failed download list (OnFailed event, ook de 0byte files)  
    Wanneer is een file download failed?  Exception tijdens download. 0Bytes downloaded (=verify DL).

* Add download of GSheets. Currently throws error, most likely because it's downloaded as .pdf.

* Some GDocs, and the new added TXT, files are downloaded with 0bytes

* Add download of non-google files like images and videos.


* When creating the local path with the Google Drive folder walker the local max path length is 160 chars. 
   This situation is not handled.

* Add a Sync (vs just download).  
    Only Sync from GDrive to local  
    Download wat ik niet heb of een nieuwere datum/tijd heeft  
    Verwijder lokaal wat niet remote staat.\




### Json configuration file

Sample file 'GDriveBackup.json'

    {
      "Version": "v0.9",
      "Application": {
        "Name": "RM Google Drive Backup",
        "Version": "v0.9"
      },
      "LastRunDate": "2023-11-15T21:13:10.0302476Z",
      "Debug": {
        "Console": true
      }
    }



