``` js
{
  entities: {
    users: {
      82: {
        id: 82,
        username: "MoneyEnjoyer"
      },
      343: {
        id: 343,
        username: "IForgetWhatIOwe"
      }
    },
    expenses: {
      1: {
        id: 1,
        owner_id: 82,
        amount: 500,
        description: "Flight to LAX",
        split_option: "equally"
      },
      2: {
        id: 2,
        owner_id: 82,
        amount: 32.87,
        description: "Movie Night",
        split_option: "percentage"
      },
      3: {
        id: 3,
        owner_id: 343,
        amount: 5.25,
        description: "Ice Cream",
        split_option: "exact amount"
      }
    },
    friends: {
      1: {
        id: 1,
        user_id: 82,
        friend_id: 343
      }
    },
    users_in_expenses: {
      1: {
        id: 1,
        user_id: 343
        expense_id: 1,
        balance: 250
      },
      2: {
        id: 2,
        user_id: 82,
        expense_id: 1,
        balance: 250
      }
    },
    groups: {
      1: {
        id: 1,
        name: "Best Buds Trip",
        type: "vacation"
      }
    },
    group_members: {
      1: {
        id: 1,
        user_id: 82,
        group_id: 1
      }
    },
    ui: {
      loading: true/false,
      modal: true/false
    },
    errors: {
      login: ["Incorrect username and/or password"],
      expense_form: ["Description cannot be blank", "Amount cannot be blank"],
      group_form: ["Name cannot be blank"]
    },
    session: {
      session: {currentUser: 343}
    }
  }
}
```