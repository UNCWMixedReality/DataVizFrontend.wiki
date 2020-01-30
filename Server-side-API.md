# users application

## /users/signup
accepts GET, POST requests<br/> 
GET returns html page<br/> 
POST

## /users/recordConsent
accepts GET, POST requests<br/>
GET returns html page<br/>
POST

## /users/retrieveUserInfo
accepts GET, POST requests<br/>
GET returns html page<br/>
POST

## /users/getName
only accepts POST requests<br/>
input
* pin (header)

returns, HttpResponse [if the request and the input are valid]
* the full name of participant, string

# tasks application

## /tasks/imageUpload
only accepts POST requests<br/>
input
* token, string (header)
* category, string (header)
* in_category, bool (header)
* images, (files)

returns, HttpResponse [if the request and the token are valid]
* a confirmation (string) that upload was successful 

# data_collection application

## /data_collection/uploadExperimentParameters
only accepts POST requests<br/>
input
* token, string (body)
* user_id, int (body)
* device, string (body)
* grid, bool (body)

returns, JsonResponse [if the request and the input are valid]
* trial_id, int (body) 

## /data_collection/sendTaskData
only accepts POST requests<br/>
input
* token, string (body)
* trial_id, int (body)

returns, JsonResponse [if the request and the input are valid]
* category, string (body)
* image_tasks, string (body) [has dict of dicts of serializedImage, photoId, imageCorrect]

## /data_collection/uploadExperimentData
only accepts POST requests<br/>
input
* token, string (body)
* trial_id, int (body)
* imageTasks 

returns, HttpResponse [if the request and the input are valid]
* a confirmation (string) that upload was successful 