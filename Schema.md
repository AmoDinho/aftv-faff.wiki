```
type FanCams {
     ID
     title
     views
     
    
}


type FanCamPost {
      ID
      fanCamAsset
      caption 
}

type Query {
    getFanCams: [FanCams]!
    getFanCamPosts: [FanCamPost]! 
} 

type Mutation {
   createFanCamPost(fanCamAsset: String!, caption: String!): FanCamPost 
}
```