# Endpoints

All endpoints expect a json body.

## /prediction

* Expected body:
  * `{"user_id":user_id_as_string}`
  * or with day: `{"user_id":user_id_as_number, "day": day_as_number}`
  * day_as_number has to be a number where 1 = monday, 7 = sunday
* Returns:
  * A json list of offered meal titles without addititves sorted by the predicted rating
  * example response body:
> {
>     "prediction": [
>         "Hähnchenbrustfilet \"Piccata Art\" mit Parmesan-Panade , Spaghetti , Tomaten-Basilikumsoße und Salat",
>         "Hirse-Käse-Schnitte  mit Zwiebel-Sahnesoße , Kroketten  und Kaisergemüse ",
>         "Broccoli mit Champignons, Shiitake und Karotten , Reis ",
>         "Mariniertes Lammfilet  und Bulgur "
>     ]
> }

## /createuser
* Creates the user with the provided user_id and saves his initial ratings in the Cloud. A user specific df_user_item and user_similarity matrix are created. 
* Expected body:
  * `{"user_id": user_id_as_string, "ratings":[int,int,int,int,int]}`
  * The 5 ratings for the decision points have to be provided
* Returns:
  * When successful, the server returns a 200 OK with the message "User created!" 

## /addrating
* Adds or updates a rating for a specified meal
* Expected body:
  * `{"user_id": user_id_as_string, "m_id": m_id_as_number, "rating":rating_as_number}`
* Returns:
  * "Rating added!" when successful

## /addadditive
* Adds additives to the users profile
* Example body:
  * `{"user_id": "konsti", "additives": ["1", "V+", "V"]}`
  * "additives" is a list of one or more additives
* Returns:
  * "Additives added!" when successful