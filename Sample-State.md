```json
{
  "entities": {
    "users": {
      "1": {
        "id": "1",
        "first_name:": "Raz",
        "last_name": "Efron",
        "date_of_birth": "1994-02-05T05:00:00.000Z",
        "Gender": "other",
        "location_id": "1",
        "profile_id": "1",
        "home_id": "1"
      },
      "2": {
        "id": "2",
        "first_name:": "Tamar",
        "last_name": "Talmon",
        "date_of_birth": "1994-10-23T04:00:00.000Z",
        "Gender": "female",
        "location_id": "2",
        "profile_id": "2",
        "home_id": "2"
      }
    },
    "profiles": {
      "1": {
        "id": "1",
        "user_id": "1",
        "hosting": "not accepting guests",
        "home_town": "Jerusalem",
        "occupation": "software engineer",
        "about_me": "I'm from Israel, I'm a vegan cook...",
        "profile_pic_url": "https://www.couchsurfing.com/people/raz-efron-1",
        "spoken_languages": "[Hebrew, English]",
        "interests": "cooking, dancing, hiking, biking",
        "references_ids": "[1,2,3]"
      }
    },
    "homes": {
      "1": {
        "id": "1",
        "owner_id": "1",
        "max_guest_num": "3",
        "last_minute_ok": true,
        "multiple_groups_ok": false,
        "preferred_gender_guest": "gender is a construct",
        "kid_friendly": true,
        "pet_friendly": false,
        "smoking_allowed": false,
        "sleeping_arrangements": "private room",
        "availability_start": "03/03/2020",
        "availability_end": "23/03/2020",
        "booking_ids": "[1,2,3]"
      }
    },
    "locations": {
      "1": {
        "id": "1",
        "city": "New York",
        "country": "USA",
      },
      "2": {
        "id": "2",
        "city": "Jerusalem",
        "country": "Israel/Palestine",
      }
    },
    "bookings": {
      "1": {
        "guest_id": "1",
        "home_id": "2",
        "start_date": "05/02/2020",
        "end_date": "15/02/2020"
      },
      "2": {
        "guest_id": "2",
        "home_id": "1",
        "start_date": "16/02/2020",
        "end_date": "22/02/2020"
      }
  },
  "references": {
      "1": {
        "author_id": "1",
        "profile_id": "2",
        "recommended ": "true",
        "body": "I would recommend staying with Tamar anytime"
      },
      "2": {
        "author_id": "2",
        "profile_id": "1",
        "recommended": "true",
        "body": "I had the best time with Raz!"
     }
   }
 },
  "errors": {
    "login": ["Password can't be blank"]
  },
  "session": { "currentUserId": "2" }
 }
}
```