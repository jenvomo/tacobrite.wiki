```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: 'aAOffice@aa.io',
        first_name: '',
        last_name: '',
        password_digest: '',
        session_token: '',
        home_loc_ln_one: '',
        home_loc_ln_two: '',
        home_loc_city: '',
        home_loc_state: '',
        home_loc_zip: '',
        home_loc_lat: '',
        home_loc_long: '',
        events: [1],
        tickets: [1]
      }
    },
    events: {
      1: {
        id: 1,
        title: 'aA Happy Hour',
        description: 'Come join your cohort mates for a brewski',
        date: 'Aug 3 2018',
        time: ,
        loc_ln_one: '',
        loc_ln_two: '',
        loc_city: '',
        loc_state: '',
        loc_zip: '',
        loc_lat: '',
        loc_long: '',
        tags: [1]
      }
    },
    tickets: {
      1: {
        id: 1,
        event_id: 1,
        price: 0.00,
        fee: 0.99,
        info: 'General admission to happy hour.',
        sale_end_date: 'Aug 2 2018 21:00:00'
      }
    },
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
