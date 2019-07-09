## Json
1. Basic Structure
    * Basic Request Structure:\
      example: http://localhost:8080/request?type=Requesttype&parameter1=1&parameter2=2&redirect=/example.jsp 
       
       * Requesttype: type of the Request
       * other Parameter: Parameter for the Request
       * Redirect: Redirects you to the path after the Request has been validated (Optional)
     
     * Basic Response Structure:
        ```json
        { "status" : "status" , "value" : "value"}
        ```
        * Status: Status of the Response (OK, ERROR)
        * Value: Value of the Response
    
2. Requests
    * Userinfo: \
        example: http://localhost:8080/request?type=UserInfo
         * Required Parameter:
             * type: "UserInfo"
        * Optional Parameter:
            * id: Id of the User
        * Response Structure:
        ```json
        { "status" : "OK" , "value" : { "_id" : "123456789" , "name" : "Examplename" , "email" : "example@example.com" , "points" : 1337 , "roleid" : "user"}}
        ```
    * CreateGame: \
         example: http://localhost:8080/request?type=CreateGame&description=bla&options=yes,no
        * Required Parameter:
            * type: "CreateGame"
            * description: Description of the Game
            * options: Vote Options (Structure: "option1,option2,...")
        * Optional Parameter:
            * timelimit: Voting Timelimit for the game.
         * Response Structure:
         ```json
         { "status" : "OK" , "value" : { "_id" : "123456789abcd"}}
         ``` 
    * CreateBet: \
         example: http://localhost:8080/request?type=CreateBet&gameId=123456789&amount=42&option=0
        * Required Parameter:
            * type: "CreateBet"
            * gameId: Id of the game
            * amount: Amount of Points
            * option: Selected Option (Starts at 0)
         * Response Structure:
         ```json
         { "status" : "OK" , "value" : { "_id" : 1}}
         ```  
    * GameList: \
         example: http://localhost:8080/request?type=GameList
        * Required Parameter:
            * type: "GameList"
         * Response Structure:
         ```json
         { "status" : "OK" , "value" : [ { "_id" : "5d07398f94c47b1c2f5ef168" , "description" : "bla" , "date" : { "$date" : "2019-06-17T06:56:15.400Z"} , "timelimit" :  null  , "creator" : "123456789" , "bets" : [ { "_id" : 0 , "user" : "987654321" , "date" : { "$date" : "2019-06-17T07:34:56.550Z"} , "amount" : 42 , "option" : 0}] , "options" : [ "yes" , "no"] , "answer" :  null }]}
         ```   
    * GameInfo: \
         example: http://localhost:8080/request?type=GameInfo&id=5d07398f94c47b1c2f5ef168
        * Required Parameter:
            * type: "GameInfo"
            * id: Game id
         * Response Structure:
         ```json
         { "status" : "OK" , "value" : { "_id" : "5d07398f94c47b1c2f5ef168" , "description" : "bla" , "date" : { "$date" : "2019-06-17T06:56:15.400Z"} , "timelimit" :  null  , "creator" : "123456789" , "bets" : [ { "_id" : 0 , "user" : "987654321" , "date" : { "$date" : "2019-06-17T07:34:56.550Z"} , "amount" : 42 , "option" : 0}] , "options" : [ "yes" , "no"] , "answer" :  null }}
         ```    
    * BetInfo: \
         example: http://localhost:8080/request?type=BetInfo&gameId=5d07398f94c47b1c2f5ef168&id=0
        * Required Parameter:
            * type: "BetInfo"
            * gameId: Game id
        * Optional Parameter:
            * id: You can get the Bet by the Id of the Bet or the UserId that created the bet if you dont provide an id
         * Response Structure:
         ```json
         { "status" : "OK" , "value" :  { "_id" : 0 , "user" : "987654321" , "date" : { "$date" : "2019-06-17T07:34:56.550Z"} , "amount" : 42 , "option" : 0}}
         ```     
    * SetAnswer: \
         example: http://localhost:8080/request?type=SetAnswer&id=5d07398f94c47b1c2f5ef168&value=0
        * Required Parameter:
            * type: "SetAnswer"
            * id: Game id
            * value: Index of the correct Answer (Starts at 0)
         * Response Structure:
         ```json
         { "status" : "OK" , "value" :  "Answer was set!"}
         ```  
    * CreateSuggestion: \
         example: http://localhost:8080/request?type=CreateSuggestion&content=example
        * Required Parameter:
            * type: "CreateSuggestion"
            * content: Content of the Suggestion
         * Response Structure:
         ```json
         { "status" : "OK" , "value" :  { "_id" : 1}}}
         ```  
    * SuggestionInfo: \
         example: http://localhost:8080/request?type=SuggestionInfo&id=5d07398f94c47b1c2f5ef168
        * Required Parameter:
            * type: "SuggestionInfo"
            * id: Suggestion id
         * Response Structure:
         ```json
         { "status" : "OK" , "value" : { "_id" : 0 , "userId" : "987654321" , "date" : { "$date" : "2019-06-17T07:34:56.550Z"} , "content" : "example", "read" : false}}
         ``` 
    * SetSuggestionRead: \
         example: http://localhost:8080/request?type=SetSuggestionRead&id=5d07398f94c47b1c2f5ef168&read=true
        * Required Parameter:
            * type: "SetSuggestionRead"
            * id: Suggestion id
            * read: read status (true/false)
         * Response Structure:
         ```json
         { "status" : "OK" , "value" : "Read was set to: true"}
         ``` 
    * GetMealToday: \
         example: http://localhost:8080/request?type=GetMealToday
        * Required Parameter:
            * type: "GetMealToday"
         * Response Structure:
         ```json
         { "status" : "OK" , "value" : [{"id":4370483,"name":"Schupfnudeln","category":"Wahlessen 1","prices":{"students":0.95,"employees":0.95,"pupils":0.95,"others":1.2},"notes":["vegetarisches Gericht","Weizen","Eier"]}]}
         ``` 
    * ClaimReward: \
         example: http://localhost:8080/request?type=ClaimReward
        * Required Parameter:
            * type: "ClaimReward"
         * Response Structure:
         ```json
         { "status" : "OK" , "value" : "42"}
         ``` 
        
## Bean
1. Basic Structure
    * Basic Request Structure:\
      example: http://localhost:8080/request?type=Requesttype&format=bean&parameter=value&redirect=/example.jsp 
       
       * Requesttype: type of the Request
       * Requestformat: Format of the Request
       * other Parameter: Parameter for the Request
       * Redirect: Redirects you to the path after the Request has been validated (Optional)
     
     * Basic Response Structure:
        * Attributename: "bean"
        * Attributevalue: Contains the Requested Bean
    
2. Requests
    * UserBean: \
        example: http://localhost:8080/request?type=UserBean&format=bean
         * Required Parameter:
             * type: "UserBean"
             * format: "bean"
        * Response: UserBean

    * BetGameBean: \
        example: http://localhost:8080/request?type=BetGameBean&format=bean&id=tz873ur93rz
         * Required Parameter:
             * type: "BetGameBean"
             * format: "bean"
             * id: Id of the Game (Optional if you only need the GameList)
        * Response: BetGameBean

    * BetBean: \
        example: http://localhost:8080/request?type=BetBean&format=bean&id=1&gameId=tz873ur93rz
         * Required Parameter:
             * type: "BetBean"
             * format: "bean"
             * id: Id of the Bet
             * gameId: Id of the Game
        * Response: BetBean

    * SuggestionBean: \
        example: http://localhost:8080/request?type=SuggestionBean&format=bean&id=tz873ur93rz
         * Required Parameter:
             * type: "SuggestionBean"
             * format: "bean"
             * id: Id of the Suggestion
        * Response: SuggestionBean