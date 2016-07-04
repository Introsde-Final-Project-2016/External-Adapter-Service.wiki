Welcome to the External-Adapter-Service wiki!

#External-Adapter-Service
This service has to external API connection. One is BMI calculator the other one is Random Famous Quotes. This service sends the necessary Json packages to the external APIs and then turns back the result to the Storege-Service.

# Operations

https://powerful-tor-71241.herokuapp.com/

**introsde/Quote/getOne - this will return one famous random quote with its author. **

Example input
`HttpResponse<JsonNode> response = Unirest.post("https://andruxnet-random-famous-quotes.p.mashape.com/?cat=famous")
.header("X-Mashape-Key", "GuCjdAkWBjmshMRXs16T2VGWetJjp1O8iU6jsnG51qatFngVJo")
.header("Content-Type", "application/x-www-form-urlencoded")
.header("Accept", "application/json")
.asJson();`

Example output
`{"quote":"I find that the harder I work, the more luck I seem to have.","author":"Thomas Jefferson","category":"Famous"}`

**introsde/BmiCalculate/{weight}/{height} - this will return the Bmi value of the person and ideal_weight suggestion. **

Example input
`HttpResponse<JsonNode> response = Unirest.post("https://bmi.p.mashape.com/")
.header("X-Mashape-Key", "GuCjdAkWBjmshMRXs16T2VGWetJjp1O8iU6jsnG51qatFngVJo")
.header("Content-Type", "application/json")
.header("Accept", "application/json")
.body("{\"weight\":{\"value\":\"85.00\",\"unit\":\"kg\"},\"height\":{\"value\":\"170.00\",\"unit\":\"cm\"},\"sex\":\"m\",\"age\":\"24\"}")
.asJson();`

Example output
`{
  "weight": {
    "kg": "85.00",
    "lb": "187.39"
  },
  "height": {
    "m": "1.70",
    "cm": "170.00",
    "in": "66.93",
    "ft-in": "5-6.9"
  },
  "bmi": {
    "value": "29.4",
    "status": "Overweight",
    "risk": "High risk of developing heart disease, high blood pressure, stroke, diabetes",
    "prime": "1.3"
  },
  "ideal_weight": "60.2kg to 73.6kg",
  "surface_area": "1.97",
  "ponderal_index": "17.3",
  "bmr": {
    "value": "1798.00"
  }`


# To run the code
go to the folder in your terminal and run 
`ant start`