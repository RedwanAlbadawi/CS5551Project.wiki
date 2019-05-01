# ModelKB DB - Project Increment 2

***

### Team Members
**Brett Recker** - Class ID: 22 <br>
**Redwan Al Badawi** -  Class ID: 1

## Increment Goals and Objectives
For this increment, I developed the app.js file for uploading files to MongoDB.  Also, I have the API set up with routes for getting experiments by the model name, a single file, and displaying images.  My app.js file implements quite a few libraries to accomplish this.  I used express, body-parser, path, crypto, mongoose, multer, multer-gridfs-storage, gridfs-stream, and method-override.

## File-Upload

I am able to upload files to MongoDB using a post method.  This uses GridFsStorage to set the file name to a random 16 byte string, keeping the original extension of the file.  It then sets the BucketName using the original filename (everything before the first underscore).

![](https://github.com/RedwanAlbadawi/CS5551Project/blob/master/Increment%203/file_upload_view.png)

![](https://github.com/RedwanAlbadawi/CS5551Project/blob/master/Increment%203/mongodb_uploaded.png)

I have the api routes set up to display all files within an experiment collection as well:

![](https://github.com/RedwanAlbadawi/CS5551Project/blob/master/Increment%203/get_collection.png)

![](https://github.com/RedwanAlbadawi/CS5551Project/blob/master/Increment%203/get_collection_api.png)

Also, a route setup to return details for a single file within a collection:

![](https://github.com/RedwanAlbadawi/CS5551Project/blob/master/Increment%203/get_single_file_api.png)

Lastly, I have a route setup to display a single image file within a collection:

![](https://github.com/RedwanAlbadawi/CS5551Project/blob/master/Increment%203/view_image_api.png)

## Outcome

To finish our project, we need to fully integrate this API with our front end angular code to display all experiement details.  We will display all the details from the metadata file as well as all associated images.  Lastly, we will provide a download link to the user for the .h5 file.