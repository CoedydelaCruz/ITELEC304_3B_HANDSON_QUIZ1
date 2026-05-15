# Bank Account System

Simple Django quiz project with an `Account` model.

## Shell Testing Commands

Run these commands for Part 2:

```powershell
python manage.py shell
```

Inside the Django shell:

```python
from accounts.models import Account

account = Account.objects.create(name="Juan", _balance=1000)
account.display_info()

account.deposit(500)
account.get_balance()

account.withdraw(300)
account.get_balance()

account.withdraw(5000)
account.get_balance()

account.display_info()
```

Expected final balance: `1200`
