* List of ingredients to be sent to the front end
   * To be displayed to the user for selection
   * Input - 
   * Output - list of ingredients
   * Format: array of strings, found in wiki
   * URL: 178.62.122.84:8080/ingredients


* List of ingredients to the back end
   * The ingredients selected by the user 
   * Input - list of ingredients
   * Output - recipe results (below)
   * Format: array of strings, found in wiki
   * URL: 178.62.122.84:8080/recipeingredients?chicken,rice,..,..

* List of recipe results
   * A list of recipes that match the ingredients selected by the user
   * Format: array of short recipe objects, found in wiki
   * URL : 178.62.122.84:8080/recipeingredients?chicken,rice,..,.. (this hasn't been finished)

* One recipe object
   * Input - recipe id
   * Output - Information for one recipe object
   * Format: recipe object, found in wiki
   * URL: 178.62.122.84:8080/recipe?id=2

* Add new recipe
   * Input - JSON in recipe format
   * Output - Same JSON
   * URL - 178.62.122.84:8080/sendRecipe

* Delete recipe
  * Input - provide id in URL as parameter
  * Output - HTTP.OK and message if successful
  * URL - 178.62.122.84:8080/deleteRecipe?id=2

* Random ingredients
  * Output - 3 ingredient names in a JSON array
  * URL - 178.62.122.84:8080/random

* Post an image
  * URL - 178.62.122.84:8080/postImage
  * Input - file: image file, name: image.jpg, recipe_id = ?, description: "some description"
  * This will return a JSON : {"image_id": 6, "image_name":"image.jpg"}

* Get image
  * URL - 178.62.122.84:8080/getImage?id=0

* Get the ids of images for a recipe
  * URL -  178.62.122.84:8080/getImageIds?id=0
  * Output - This will return a JSON array of the ids of the images - you will need to perform seperate calls using Get image REST service on each of these IDs per recipe
  
  
