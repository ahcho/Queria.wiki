``` 
entities: {
    users: {
      1: {
        id: 1,
        username: "gchopper",
        name: "Grace Hopper",
        email: "grace.hopper@queria.com",
      },
      2: {
        id: 2,
        username: "philking",
        name: "Anthony Pagden",
        email: "anthony.pagden@queria.com",
      },
      3: {
        id: 3,
        username: "rbgthebest",
        name: "Ruth Bader Ginsburg",
        email: "ruth.bader.ginsburg@queria.com",
      }
    },
    questions: {
      1: {
        id: 1,
        title: "What is a silver snoopy award?",
        body: "My friend told me her sister got a silver snoopy award from NASA, can someone tell me what that is?",
        tag: "science",
        author_id: 2
      },
      2: {
        id: 2,
        title: "I'm allergic to dogs, should I get a dog?",
        body: "I'm allergic to dogs, but I really want to get a dog. Should I get a dog? if so, what kind of dog should I get?",
        tag: "science",
        author_id: 2
      },
      3: {
        id: 3,
        title: "Is a college degree worth it?",
        body: "I think college education is overrated, but my parents ask me that it's a must. Should I go to college?",
        tag: "education",
        author_id: 2
      },
    answers: {
      1: {
        id: 1,
        body: "The Silver Snoopy award is a special honor awarded to NASA employees and contractors for outstanding achievements related to human flight safety or mission success",
        question_id: 1,
        author_id: 1
      },
      2: {
        id: 2,
        body:  "silver snoopy award? I never heard of it. Did you make that up?",
        question_id: 1,
        author_id: 2
      },
      3: {
        id: 3,
        body: "Yessss, you should get a hypoallergenic dog! I recommend Golden doodle.",
        question_id: 2,
        author_id: 1
      },
      4: {
        id: 4,
        body: "Noooo, if you are allergic to dogs, you shouldn't get a dog!!!",
        question_id: 2,
        author_id: 3
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    password: ["Password must be at least 7 characters long"],
    signup: ["User name is taken"]
  },
  session: { 
    currentUserId: 1 
  }
}
```