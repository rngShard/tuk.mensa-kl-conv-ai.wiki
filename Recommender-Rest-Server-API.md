# Endpoints

All endpoints expect a json body.

## /prediction

* Expected body:
  * `{"user_id":user_id_as_number}`
  * or with day: `{"user_id":user_id_as_number, "day": day_as_number}`
  * day_as_number has to be a number where 1 = monday, 7 = sunday
* Returns:
  * A list of offered meals sorted by the predicted rating