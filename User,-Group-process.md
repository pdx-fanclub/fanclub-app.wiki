1.	Sign Up as User
POST:   localhost:3000/api/auth/signup


{
    "username": "gnkatchmar",
    "password": "1234"
}


	POPULATES: "_id" : ObjectId("582cc6bbc9e2e50da0e73a46")


2.	Add Spotify info to User
PUT:  localhost:3000/api/spotify-user/582cc6bbc9e2e50da0e73a46


	Authorization Oauth 2.0 with refreshed Spotify token


		POPULATES: "spotifyUserData" : {
        			"id" : "1164499821",
        			"href" : "https://api.spotify.com/v1/users/1164499821",
       			 "email" : "gunk55@msn.com",
       			 "display_name" : "Greg Katchmar"
    		}
3.	Add new Group
POST:	 localhost:3000/api/groups


	{
   	   "groupName": "Yucky Kids",
    	   "description": "People who grew up too late"
}


	POPULATES: "_id" : ObjectId("582ccd038735a523981685c3")


4.	Join Group and User with each other
PUT:  localhost:3000/api/groups/582ccd038735a523981685c3/users/582cc6bbc9e2e50da0e73a46


=================
5.	Look at Users (curated view)
GET:  localhost:3000/api/users


	[
  {
    "_id": "582cc6bbc9e2e50da0e73a46",
    "username": "gnkatchmar",
    "groupId": [
      {
        "_id": "582ccd038735a523981685c3",
        "groupName": "Yucky Kids"
      }
    ]
  }
]




6.	Look at Groups (curated view)
GET:	localhost:3000/api/groups


	[
  {
    "_id": "582ccd038735a523981685c3",
    "groupName": "Yucky Kids",
    "description": "People who grew up too late",
    "memberId": [
      {
        "_id": "582cc6bbc9e2e50da0e73a46",
        "username": "gnkatchmar"
      }
    ]
  }
]




	


