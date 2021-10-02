```json
{
    "session": {
        "user": {
            "id": 1,
            "first_name": "Chadwick",
            "last_name": "Yamamoto",
            "username": "DemoUser",
            "email": "demo@demo.com",
            "img_url": "url",
            "suggestions": [1, 2, 3, 4, 5],
            "sightings": [1, 2, 3, 4, 5]
        }
    },

    "users": {
        "1" : {
            "id": 1,
            "username": "DemoUser",
            "img_url": "url"
        }
    },

    "animals": {
        "1": {
            "id": 1,
            "group": "mammal",
            "family": "felidae",
            "species": "cat",
            "sub_species": "ragdoll",
            "sightings": [1, 2, 3, 4, 5],
            "animal_tags": [1, 5],
            "regions": [1, 3],
            "comments": [1, 2, 3, 4, 5]
        }
    },

    "animal_tags": {
        "1": {
            "id": 1,
            "name": "terrestrial" 
        },
        "2": {
            "id": 2,
            "name": "volant" 
        },
        "3": {
            "id": 3,
            "name": "freshwater" 
        },
        "4": {
            "id": 4,
            "name": "marine" 
        },
        "5": {
            "id": 5,
            "name": "vertebrate" 
        },
        "6": {
            "id": 6,
            "name": "exoskeleton" 
        }
    },

    "regions": {
        "1": {
            "id": 1,
            "name": "Amazon Rainforest",
            "climate": "Tropical",
            "continent": "South America",
            "img_url_1": "url",
            "img_url_2": "url",
            "img_url_3": "url",
            "img_url_4": "url",
            "img_url_5": "url",
            "animals": [1, 3, 6, 9]
        }
    },

    "sightings": {
        "1": {
            "id": 1,
            "description": "I saw a Snow Leopard!! Check it out!",
            "sighting_latitude": 48.638188,
            "sighting_longitude": 90.784787,
            "timestamp": "10-04-19 12:00:17",
            "img_url_1": "url",
            "img_url_2": "url",
            "img_url_3": "url",
            "img_url_4": "url",
            "img_url_5": "url",
            "user_id": 1,
            "animal_id": 1,
            "comments": [1, 2, 3, 4, 5]
        }
    },

    "suggestions": {
        "1": {
            "id": 1,
            "type": "region",
            "title": "Mount Fuji",
            "description": "Please add a region section for Mount Fuji! This mountain is very cool and I'd love if you added it!!!!!",
            "img_url": "url",
            "user_id": 1
        }
    },

    "comments": {
        "1": {
            "id": 1,
            "content": "Wow! That Snow Leopard is beautiful!",
            "user_id": 1,
            "sighting_id": 1
        }
    }
}
```