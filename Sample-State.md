# Sample State
``` JS
{
 entities: {
  currentUser: {
   1: {
      id: 1,
      firstName: 'Mike',
      lastName: 'Milone',
      image: 'fssdf234s.jpeg',
      birthday: '1989-10-17',
      sex: 'Male',
      email: 'tailor345@hotmail.com',
      password_digest: '3343wsdGSsr53F',
      session_token: '23Gdsds56577sdsGGEES36575dehdF',
      friends: [2, 4, 8, 232, 643],
      posts: [1, 3, 6, 34, 644, 765],
      friendPosts: [42, 65, 102, 645],
      friendRequests: [3,5,9]
    }
  }

  comments: {
    1: {
      id: 1,
      postId: 45,
      ownerId: 1,
      commentId,
      text: 'thats an amazing picture you took',
      comments: [8,11,14]
    }
  }

  posts: {
    1: {
      id: 1,
      text: 'Going to Japan',
      image: 'link',
      ownerId: 245,
      comments: [1,3,5,7,9]
    }
  }

  ui: {
    dropDowns: [],
    modal: [messages, pictures, edit profile],
    popUp: [chats]
  }

  errors: {
    login: ['invalid credentials'],
    signUp: ['must fill first name', 'must fill last name', 'password required', 'must select gender', 'must input email'],
    post: ['post can\'t be blank'],
    comment: ['comment can\'t be blank']
  }
}
```
