# Sample State

{
  entities: {
    user: {
      1: {
        id: 1,
        firstName: 'Mike',
        lastName: 'Milone',
        image: 'image info',
        religion: 'Catholic',
        birthday: '1989-10-17',
        sex: 'Male',
        homeTown: 'Brooklyn, NY',
        relationshipStatus: 'Taken',
        significantOtherId: 21,
        political: 'None',
        currentLocation: 'Manhatten, NY',
        interests: 'watching movies',
        activities: NULL,
        music: 'Sekai no Owari',
        tv: NULL,
        books: NULL,
        aboutMe: 'A boy trying to make it in a/A',
        hs_info: 'Xaverian High School',
        educationHistory: 'Went to Temple University',
        workHistory: 'Worked at Google',
        onlinePresence: true,
        email: 'yamatailor@hotmail.com',
        password: '3343wsdGSsr53F',
        session_token: '23Gdsds56577sdsGGEES36575dehdF',
        family: 'Jane, Mike'
      }
      2: {
        Repeat
        // NB
        // Should I possibly have job info on a different table pointing
        // to the user? or possibly have an array of ids for family?
        // been thinking if possibly some info should be on there own table
        // for example school information could be associated with a user
        // but have multiple attributes such as school name, year, major etc.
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
    // NB
    // Been thinking about this section regarding what we were told
    // yesterday. Should I instead be placing our friends within an array
    // under user? I thought a seperate table would be feaseble including for
    // our following users info but it seems like the best route would be
    // to put it in an array?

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
