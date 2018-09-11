= Example JSONs

=== Bill where prices are split equally on everyone (creditor, and debtors)

```json
{
    "creditor": "creditor",
    "debtors":[
        "debtor1", "debtor2"
    ],"products":[
        {
            "everyonePays": true,
            "price": 10.0
        },
        {
            "everyonePays": true,
            "price": 15.2
        }
    ]
}
```

=== Bill with personal items
```json
{
    "creditor": "creditor",
    "products":[
        {
            "everyonePays": false,
            "debtor": "debtor1",
            "price": 10.0
        },
        {
            "everyonePays": false,
            "debtor": "debtor2",
            "price": 15.2
        }
    ]
}
```
=== Bill with personal items
```json
{
    "creditor": "creditor",
    "debtors": [
        "debtor1", "debtor2", "debtor3"
    ], "products":[
        {
            "everyonePays": true,
            "price": 40.7
        },
        {
            "everyonePays": false,
            "debtor": "debtor2",
            "price": 15.2
        }
    ]
}
```


.Debt
```
dsa
```