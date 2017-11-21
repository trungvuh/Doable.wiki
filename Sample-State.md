# Sample State  
 
```js   
{  
    entities: {  
    projects: {  
      1: {  
        id: 1,
        name: 'How to make an infinity table',
        description: '1st Step, 2nd Step, 3rd Step, etc.',
        img_url: "https://i.ytimg.com/vi/lMyDqoI4KII/maxresdefault.jpg"
        comment_ids:[3,5,7]
      },
      2: {
        id: 2,
        name: 'How to create a costume cosplay',
        description: '1st Step, 2nd Step, 3rd Step, etc.',
        img_url: "https://cdn2.ettoday.net/images/283/d283398.jpg"
        comment_ids:[2,4,6]
      },
      3: {
        id: 3,
        name: 'How to make a croissant ',
        description: '1st Step, 2nd Step, 3rd Step, etc.',
        img_url: "https://gailsbread.co.uk/order/94-thickbox_default/croissant.jpg"
        comment_ids:[1,8]
      },
    },
    comments: {
      1: {
        id: 1,
        author: {
          id: 4,
          username: "Bob"
        },
        project_id: 3,
        body: "The croissant was absolutely amazing!"
      },
      2: {
        id: 2,
        author: {
          id: 1,
          username: "Annchi"
        },
        project_id: 2,
        body: "That is my favorite character"
      }
    },
    users: {
      1: {
        id: 1,
        username: "Annchi"
      },
      2: {
        id: 2,
        username: "Roger"
      }
    } 
    }  
    ui: {
    loading: true/false
    },
    errors: {
      login: ["Invalid Username or Password Combination"],
      commentForm: ["Body can not be blank."]
    },
    session: {
      currentUser: {
        id: 2,
       username: "Roger",
      }
    }
  }