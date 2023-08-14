1. Inside of the "assets" folder, create a new folder. Each folder is currently named after the hall the tours covers. For example, the folder called "vari" covers Vari hall. The folder called "scdi" covers Sobrato campus. The naming is important as it is the key that will be referred to throughout the app. 

2. Used assetUtils file to do following: 
   a. Add new space ID under getModelSid. The key is the folder's name, what you return is the Sid of the space. 
   b. There is also getImage function, works with tagsUtil file to get the images and edit the hotspots.  
   c. For hotspots.json file (was taken from Treedis), replace tourID with key (folder name). For example, ``` "tourId":"vari" ```. Note that hotspots is a collection so you will need to replace all occurrences of tourID with the key. 

```
export const getImage = (key: string, label: string) => {
	if (key === "vari") {
		return getVariImage(label);
	} else if (key === "scdi") {
		return getSCDIImage(label);
	} else {
		return getVariImage(label);
	}
};



```
   