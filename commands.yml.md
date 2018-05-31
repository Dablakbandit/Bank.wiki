```
Bank:
  Command: bank
  Argument:
    Add:
      Command: add
      Permission: bank.add
      Argument:
        Chest:
          Command: chest
          Permission: bank.add
        Citizen:
          Command: citizen
          Permission: bank.add
          Info:
          - '[name] [type]'
    Admin:
      Command: admin
      Permission: bank.admin
      Aliases:
      - abank
      Argument:
        Loans:
          Command: loans
          Permission: bank.admin
          Argument:
            Clear:
              Command: clear
              Permission: bank.admin
              Info:
              - <uuid>
            Remove:
              Command: remove
              Permission: bank.admin
              Info:
              - <loan_id>
        Open:
          Command: open
          Permission: bank.admin
          Info:
          - <name> [disable]
        Openu:
          Command: openu
          Permission: bank.admin
          Info:
          - <uuid> [disable]
    Cleanup:
      Command: cleanup
      Permission: bank.cleanup
    Exp:
      Command: exp
      Permission: bank.exp
      Argument:
        View:
          Command: view
          Permission: bank.exp
        Deposit:
          Command: deposit
          Permission: bank.exp
          Info:
          - all
          - <amount>
        Withdraw:
          Command: withdraw
          Permission: bank.exp
          Info:
          - all
          - <amount>
    Give:
      Command: give
      Permission: bank.give
      Info:
      - <name> <json>
    Json:
      Command: json
      Permission: bank.json
    Lock:
      Command: lock
      Permission: bank.lock
      Info:
      - <name> <true/false>
    Log:
      Command: log
      Permission: bank.log
      Info:
      - <uuid> [timestamp:true/false]
    Lookup:
      Command: lookup
      Permission: bank.lookup
      Info:
      - <username>
    Money:
      Command: money
      Permission: bank.money
      Argument:
        Balance:
          Command: balance
          Permission: bank.money
        Deposit:
          Command: deposit
          Permission: bank.money
          Info:
          - all
          - <amount>
        Withdraw:
          Command: withdraw
          Permission: bank.money
          Info:
          - all
          - <amount>
    Open:
      Command: open
      Permission: bank.open
    Pin:
      Command: pin
      Permission: bank.pin
      Argument:
        Reset:
          Command: reset
          Permission: bank.pin
          Info:
          - <name>
    Reload:
      Command: reload
      Permission: bank.reload
    Remove:
      Command: remove
      Permission: bank.remove
      Argument:
        Chest:
          Command: chest
          Permission: bank.remove
        Citizen:
          Command: citizen
          Permission: bank.remove
    Slots:
      Command: slots
      Permission: bank.adminslots
      Argument:
        Add:
          Command: add
          Permission: bank.adminslots
          Info:
          - <name> <amount>
        Remove:
          Command: remove
          Permission: bank.adminslots
          Info:
          - <name> <amount>
        Set:
          Command: set
          Permission: bank.adminslots
          Info:
          - <name> <amount>
        Reset:
          Command: reset
          Permission: bank.adminslots
          Info:
          - <name>
        Resetall:
          Command: resetall
          Permission: bank.adminslots
    Time:
      Command: time
      Permission: bank.time
    Top:
      Command: top
      Permission: bank.top
    Update:
      Command: update
      Permission: bank.update
      Info:
      - <name>
```
