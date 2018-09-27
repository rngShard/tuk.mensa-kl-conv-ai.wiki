# Endpoints

All endpoints expect a json body.

## /prediction

* Expected body:
  * `{"user_id":user_id_as_string}`
  * or with day: `{"user_id":user_id_as_number, "day": day_as_number}`
  * day_as_number has to be a number where 1 = monday, 5= Friday. 8 = Monday to Friday.
* Returns:
  * "day": the selected day, 8 for Week
  * A json list of lists of offered meal title without addititves with the highest rating. Each day is saved as a seperate list
  * example response body:
`{`
    `"day": 3,`
    `"meals": [`
        `[`
            `"Winzerknorze  mit Schmorzwiebelsoße und Kartoffelsalat ",`
            `"Hacksteak \"Croatia\"  mit Ajvar-Dip, Pommes frites und Krautsalat ",`
            `"Vollkorn-Pilzbratling  mit Ajvar-Dip , Pommes frites  und Krautsalat ",`
            `"Griechische Gemüsepfanne mit Rinderhackfleisch , Nudel-Reis "`
        `]`
    `]`
`}`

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