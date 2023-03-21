
In this section we'll make a simple REST API that allows us to:

Create stores, each with a name and a list of stocked items.
Create an item within a store, each with a name and a price.
Retrieve a list of all stores and their items.
Given its name, retrieve an individual store and all its items.
Given a store name, retrieve only a list of item within it.

This is how the interaction will go!

INSOMNIA FILES
Remember to get the Insomnia files for this section or for all sections [here](https://rest-apis-flask.teclado.com/insomnia-files/)!

Create stores
Request:

POST /store {"name": "My Store"}

Response:

{"name": "My Store", "items": []}

Create items
Request:

POST /store/My Store/item {"name": "Chair", "price": 175.50}

Response:

{"name": "Chair", "price": 175.50}

Retrieve all stores and their items
Request:

GET /store

Response:

{
    "stores": [
        {
            "name": "My Store",
            "items": [
                {
                    "name": "Chair",
                    "price": 175.50
                }
            ]
        }
    ]
}

Get a particular store
Request:

GET /store/My Store

Response:

{
    "name": "My Store",
    "items": [
        {
            "name": "Chair",
            "price": 175.50
        }
    ]
}

Get only items in a store
Request:

GET /store/My Store/item

Response:

[
    {
        "name": "Chair",
        "price": 175.50
    }
]

[Edit this page](https://github.com/tecladocode/rest-apis-flask-python/tree/develop/docs/docs/03_first_rest_api/01_project_overview/README.md)



