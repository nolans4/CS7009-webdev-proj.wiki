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
   * URL: 178.62.122.84:8080/recipes?id=2
