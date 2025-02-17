# The Budget

Welcome to the wiki of this repository, where you can find all the details of every functionality.

[Project Glossary](https://github.com/eduardomessias/the_budget/wiki/Glossary)

## Requirements

### Rq1: Budget overlapping

A budget should be the financial goal tracking of a budgeting period. A budgeting period is a calendar period with start and end dates.

It should not be possible for two different budgets to co-exist for one single user in the same budgeting period. In other words, two different budgets can not overlap. That's because it makes no sense to use the same source of income or expense in two different financial goals, knowing they will impact each other's achievement.

_[Check out the code of this requirement.](https://github.com/eduardomessias/the_budget/tree/rq1-budget-overlapping)_

### Rq2: Budget overall balance

A budget overall balance is dynamic and it is composed by the sum of the amounts of its entries, both incomes and expenses.

- Ac1: The balance is the result of a sum operation.
- Ac2: The sum operation should consider only valid entries.
    - Cn1: Expense amount is negative
    - Cn2: Budget entry is not deleted

_[Check out the code of this requirement.](https://github.com/eduardomessias/the_budget/tree/rq2-budget-overall-balance)_

### Rq3: Current active budget

The current active budget is the one - compared to the others - which its budgeting period overlaps the current calendar date.

_[Check out the code of this requirement.](https://github.com/eduardomessias/the_budget/tree/rq3-current-active-budget)_

### Rq4: Category

The category represents a budgeting category and it is composed by a name and the amount. The user can define one or more categories, and he can associate an entry to it.

### Rq5: Distance from target

The distance between the active budget overall balance and the goal it intends to achieve is what we call the "distance from target". This property should always be in the perspective of the user, which means to be visible and well indicated.

### Rq6: Export budget

The budget can be exported to a readable format like a CSV file. If the user decides to maintain budgets backup on their own, we must enable them to.

### Rq7: Import budget

Given it must be possible to export a budget to a CSV file, the option to import a CSV file and rebuild a budget from it must also be possible.




