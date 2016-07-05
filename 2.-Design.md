#Design

###RESTful API:
Our team used Apiary to document a RESTful API that other services may use to access our card data. For the first phase of the project, we implemented two endpoints: one which allows access to all card data, and one which allows the user to fetch information about a specific card.

###Get All Card Data
Request URL: http://itstimetoduel.me/apiv1/cards
Request Method: GET
Request Parameters: None

Response Format: JSON
Response Payload:

[

    {
       < card-1-data >
    },
    {
        < card-2-data >
    },
    ...,
    {
        < card-n-data >
    }

]

###Get Data for One Card
Request URL: http://itstimetoduel.me/apiv1/cards/<card-id>
Request Method: GET
Request Parameters: 
card-id: This is an integer that identifies the card which the user wants to retrieve information about.

Response Format: JSON
Response Payload:
            
            {

                "id": "15",
                "card_type": "machine",
                "subtype": "effect",
                "family": "dark",
                "name": "Jinzo",
                "text": "Trap Cards cannot be activated. The effects of all face-up Trap Cards are negated.",
                "attack": "2400",
                "defense": "1500",
                "level": "6"

            }
