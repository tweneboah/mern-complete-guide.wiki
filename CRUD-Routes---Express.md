## POST REQUEST

* First configure express to pass json files
```js
  app.use(bodyParser.urlencoded({extended: true}));
  app.use(bodyParser.json())
```

* Create an instance of the model , in my case it's Expense model and pass ```req.body``` to it. 
* Remember that the req.body contains the same fields as our model

```js
const Expense = require("../models/Expenses");
```

```js
expensesRoute.post("/expenses", (req, res) => {
  const expense = new Expense(req.body);
  expense.save((err, expenseCreated) => {
    if (err) {
      return res.json({ success: false, err });
    } else {
      res.status(200).json({
        success: true,
        expense: expenseCreated
      });
    }
  });
});


```

