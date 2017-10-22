# Sample State

    {
     entities: {
      user: {
       1: {
        id: 1,
        firstName: 'Mike',
        lastName: 'Milone',
        image: 'image info',
        birthday: '1989-10-17',
        sex: 'Male',
        onlinePresence: true,
        email: 'yamatailor345@hotmail.com',
        password_digest: '3343wsdGSsr53F',
        session_token: '23Gdsds56577sdsGGEES36575dehdF',
      }
    }

    friend: {
      1: {
        id: 1,
        userIdOne: 1,
        userIdTwo: 54
      }
    }

    friendRequest: {
      1: {
        id: 1,
        userIdFrom: 3,
        userIdTo: 324
      }
    }


    comment: {
      1: {
        id: 1,
        postId: 45,
        ownerId: 1,
        text: 'thats an amazing picture you took'
      }
      2: {
        id: 2,
        postId: 45,
        ownerId: 45,
        text: 'Where was it taken?'
      }
    }

    post: {
      1: {
        id: 1,
        text: '',
        image: 'link',
        ownerId: 245
      }
    }

    photo: {
      1: {
        id: 1,
        ownerId: 1,
        caption: 'Climbing Mount Fuji',
        image: 'src/link'
        albumId: 1
      }
    }

    album: {
      1: {
        id: 1,
        ownerId: 3796,
        name: 'Japan',
        description: 'My adventures',
        location: 'Japan, Tokyo'
      }
    }

    like: {
      1: {
        id: 1,
        likerId: 375,
        likedId: 38964
      }
    }

    follow: {
      1: {
        id: 1,
        followerId: 346,
        followeeId: 212
      }
     }
    }

    ui: {
     dropdowns: [],
     modal: [messages, pictures, etc],
     popUp: [chats]
    }

    errors: {
     login: [invalid email/password]
     signUp: [must fill out basic requirements]
    }
   }
