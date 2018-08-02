## State Shape
```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: 'aAOffice@aa.io',
        events: [1]
      }
    },
    events: {
      1: {
        id: 1,
        title: 'aA Happy Hour',
        description: 'Come join your cohort mates for a brewski',
        date: 'Aug 3 2018',
        time: ,
        location: 'aA office',
        tags: [1]
      }
    },
    tickets: {},
    categories: {
      1: {
        id: 1,
        title: 'Networking',
        description: 'Hobbiests unit, business meetups, and discussions'
      }
    }
  },
  session: { currentUser: 1 },
  ui: {
    loading: true/false
  },
  errors: {
    usersErrors: {},
    eventsErrors: {},
    ticketsErrors: {},
    categoriesErrors: {}
  }
}
```
