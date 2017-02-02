# Main Menu

* File
  * View History
  * Change User 
  * Exit

* Edit
  * Copy
  * Paste

* **Action**

![The Action menu.](https://github.com/MCZbase/DataShot_DesktopApp/blob/master/docs_manual/screenshots/Screenshot_action_dialog.png?raw=true)

  * Database One File
  * Preprocess All (administrators only, primarily for early deployment/development).  
  * **Preprocess a Directory**  Create specimen records from image files in one directory.
  * Redo OCR for a Directory
  * Redo OCR for All
  * **Reccheck cases of Whole Image Only** (for one directory)
  * Recheck all cases of whole image only
  * Scan a file for barcodes (checks a file without creating database records).
  * **Cleanup deleted images**  Remove database records of images that have been deleted from the file system (does not remove any related specimen records).  Useful for cleaning up file renaming and when reimaging specimens when the first image was found to be deficient after preprocessing.
  * Load Data
  * List Running Jobs
![List of three running jobs in the ListRunningJobs dialog.](https://github.com/MCZbase/DataShot_DesktopApp/raw/master/docs_manual/screenshots/Screenshot_listRunningJobs.png)
  * Create Unit Tray labels (You are better off using the [Precapture](https://github.com/MCZbase/PreCapture) application instead).

* Data
  * **Search** The main entry point for data transcription - search for images to work on.
  * VerbatimTranscription());
  * VerbatimClassification());
  * Browse Images (Administrator only) Only intended for use on development setups with small numbers of images.
  * Browse Specimens (Administrator only) Only intended for use on development setups with small numbers of records.
* Quality Control
  * Check for Barcodes in Image File  Useful for testing a template, or checking the quality of a particular file.  Checks the file for barcodes and tries to detect which template to use, without creating any records in the database.
  * QC Barcodes Useful if your barcode numbers are expected to be in complete continuous sequences.
  * **Reconcile Image Files With Database**  Check that each image file under the image base has one and only one database record.  Produces a report listing files that conform to the expected filenaming pattern which are not present in the database and image records in the database that were not found on the expected location on the (mounted) filesystem.https://github.com/MCZbase/DataShot_DesktopApp/blob/master/docs_manual/screenshots/Screenshot_ReconcileImageFilesReport.png?raw=true
* Configuration
  * Edit Templates
  * Preferences
  * Users
  * Change My Password
* Help
